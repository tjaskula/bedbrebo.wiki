# Bookings Bounded Context

The first exploration of the Booking Bounded Context has been made in [Session 1](Session1). However this design has several flaws. We started to model the process manager without exploring other alternatives.

## Business scenario

The scenario we want to consider is when a guest tries to book a lodging. The system must:

* Check the availability of the lodging
* Record the details of the booking request
* Update the availability of the lodging

> Scenarios are inspired by those from [CQRS Microsoft Journey](https://msdn.microsoft.com/en-us/library/jj591570.aspx). The problem is similar to the reservation pattern used by Microsoft team.

The first considered scenation uses two separates aggregates:

<a href="img/bookingAggregateScenario1.png" target="_blank"><img alt="Booking aggregate scenarion 1" src="img/bookingAggregateScenario1.png" width=480 /></a>

Let's describe the steps:

1. The UI sends a command make a booking request on behalf of guest x for a lodging 343. The command is routed to the **BookingRequest** aggregate.
2.  The **BookingRequest** aggregate raises an event that reports than a booking request has been created. The event is routed to the **Lodging** availability aggregate.
3. The **LodgingAvailability** aggregate for ID 343 is rehydrate from the data store.
4. The **LodgingAvailability** aggregate updates the lodding availability status for a period of time.
5. The updated version of **LodgingAvailability** aggregate is persisted into the data store.
6. The new **BookingRequest** aggregate with ID 6554 is persisted into the data store.

