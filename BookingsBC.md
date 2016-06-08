# Bookings Bounded Context

The first exploration of the Booking Bounded Context has been made in [Session 1](Session1). However this design has several flaws. We started to model the process manager without exploring other alternatives.

## Business scenario

The scenario we want to consider is when a guest tries to book a lodging. The system must:

* Check the availability of the lodging
* Record the details of the booking request
* Update the availability of the lodging

> Scenarios are inspired by those from [CQRS Microsoft Journey](https://msdn.microsoft.com/en-us/library/jj591570.aspx). The problem is similar to the reservation pattern used by Microsoft team.

## Considered approaches

The first considered approach uses two separates aggregates:

<a href="img/bookingAggregateScenario1.png" target="_blank"><img alt="Booking aggregate scenarion 1" src="img/bookingAggregateScenario1.png" width=480 /></a>

The steps from the diagram are as follows:

1. The UI sends a command make a booking request on behalf of guest x for a lodging 343. The command is routed to the **BookingRequest** aggregate.
2.  The **BookingRequest** aggregate raises an event that reports than a booking request has been created. The event is routed to the **Lodging** availability aggregate.
3. The **LodgingAvailability** aggregate for ID 343 is rehydrate from the data store.
4. The **LodgingAvailability** aggregate updates the lodding availability status for a period of time.
5. The updated version of **LodgingAvailability** aggregate is persisted into the data store.
6. The new **BookingRequest** aggregate with ID 6554 is persisted into the data store.

The second considered approach uses a single aggregate:

<a href="img/bookingAggregateScenario2.png" target="_blank"><img alt="Booking aggregate scenario 2" src="img/bookingAggregateScenario2.png" width=480 /></a>

The steps from the diagram are as follows:

1. The UI sends a command make a booking request on behalf of guest x for a lodging 343. The command is routed to the **Lodging** aggregate of ID 343.
2. The **Lodging** aggregate with an ID of 343 is rehydrated from the data store.
3. The **BookingRequest** entity queries **LodgingAvailability** entity to see if the lodging is available for booking and updates the **Lodging** availability.
4. The **LodgingAvailability** entity updates it's avaiability.
5. The **Lodging** aggregate is persisted to the data store.

The third considered approach uses a process manager:

<a href="img/bookingAggregateScenario3.png" target="_blank"><img alt="Booking aggregate scenario 3" src="img/bookingAggregateScenario3.png" width=480 /></a>

The steps from the diagram are as follows:

1. The UI sends a command make a booking request on behalf of guest x for a lodging 343. The command is routed to the **BookingRequest** aggregate.
2. The new **BookingRequest** aggregate is persisted with ID 6554 to the data store.
3. The **BookingRequest** aggregate raises an event that reports than a booking request has been created. The event is handled by the **ReservationProcessManager** class.
4. The **ReservationProcessManager** class determines that the command should be sent to the **LodgingAvailability** aggregate with an ID of 343.
5. The **LodgingAvailability** aggregate for ID 343 is rehydrate from the data store.
6. The updated version of **LodgingAvailability** aggregate is persisted into the data store.

## Comparaison of approaches

We have to consider several factors for each approach. Thses factors are:

* Validation od lodging availability
* Transaction boundaries
* Mulitple user concurrency

Let's compare different approaches:

  Scenario | Validation | Transaction | Concurrency
--- | --- | --- | ---
Scenario 1 | Before a guest can book a lodging the system must validate that the **Lodging** is not already booked. The validation must take place either in **BookingRequest** or **LodgingAvailability** aggregate. If **BookingRequest** is checking the avaiability it cannot raise the event before the **LodgingAvailability** confirms that the lodging is available. If the **LodgingAvailability** is validating the availability, then the **BookingRequest** aggregate has to rollback if for some reason the lodging cannot be booked. | Two transactions are needed. One when the **BookingRequest** is persisted and the second one when **LodgingAvailability** aggregate is updated. The system must be consistent so both f the transactions must succeed. | Because of the two transactions the system must have a compensation logic in a case a booking request cannot be made. Thus the overal system is more complex.
Scenario 2 | This approach is similar to the first one except that the validation is done between **BookingRequest** and **LodgingAvailability** entities inside the **Lodging** aggregate. | Single transaction in the **Lodging** aggregate. | The transaction spans the check for lodging avaiability thus in a case of multiple bookings the overal system must block all new incoming booking request until the check for the current booking request is performed.
Scenario 3 | Aggregates exchange messages through Process manager which coordinates wheter the guest can make a booking for a lodging | The same as the Scenario 1 | The process manager coordinates the two separate aggregates by sending messages. Thus in a case of failure is easier to handle the whole booking workflow.