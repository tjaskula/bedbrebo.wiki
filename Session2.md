# Journey 1, defining a domain

**The goal:** Introduce Domain Driven Desing, explore the domain using Event Storming, find Bounded Contexts, make up an Ubiquitous Language.

## Session 2 goal: Explore Offer Management and Reservation Bounded Contexts.

*The session was held on 8th of March 2016. Were present Guillaume, Dragos, David, Khang, Loic, Florian, and Me (Thomas)*

Note: This one will be tough to describe as I'm writing the log book from the session 2 long time after it happenend. Let's bring it to the bare minimum.

We were mainly exploring two main Bounded Contexts

### Offer Management Bounded Context

#### User Story 1

```
As a Business Customer
I want to be able to manage my lodging offers
So that the offer is browsable in the bedbrebo catalog when I publish it
And the traveler is able to book a stay
```

To explore this scenario everybody agreed quite quickly on the following:

**Commands:**

- Publish : The draft lodging offer is published and thus is visible and browsable in the public bedbrebo catalog.
- Unpublish : The draft lodging offer is unpublished and is no longer available in the bedbrebo catalog.

**Events:**

The events are self describing

- OfferPublished
- OfferUnpublished

**Aggregate:**

- Offer

### Bookings Bounded Context

The bookings user story is more involved

#### User Story 1

```
As a guest
I want to book a lodging
So that I'm sure my reservation is taken into acount for a given period of time
```

This user story seems very simple. However in practice it's not at all. First of all the main problem we had is to ensure that another user doesn't book the same lodging for the same period of time.

We have came up with the following scenario:

The guest who is interested in a lodging offer sends a command **MakeBooking**. The system need to check wheter the lodging is still available. It sends another command **CheckAvailability** to the **OfferAvailability** aggregate. Then if the offer is still available an event **AvailabilityCheckSucceeded** is raised, otherwise **AvailabilityCheckFailed** is raised and the error is reported to the user. In the case of success we need to present the user with the payment. The system issues the **MakePayment** command to the **Payment** aggregate. If this is the success the **PaymentSucceeded** event is raised, otherwise **PaymentFailed** event takes place and the error is reported to the user. In the case of success the **BookingConfirmed** event is raised. If the Guest leaves the browser page or if the booking process is too long the **BookingExpired** event is raised.

As you may guesed, we have introduced the `process manager`. It seemed like a good fit to coordinate all the commands and events. The only problem is that I'm not comfortable without exploring any alternatives. This will be the task for the Session 3.

This is what we got :

<a href="img/IMG_1144.jpg" target="_blank"><img alt="BedBreBo booking process" src="img/IMG_1144.jpg" width=480 /></a>

### Conclusion

We started to explore the business process of booking a lodging by the Guest. We have introduced a process manager which seems to early at that stage without even considering any alternatives. For the whole list of events [look here](Events), Commands [here](Commands) and Ubiquitous Language [look here](Ubiquitous).

[@tjaskula](https://twitter.com/tjaskula)