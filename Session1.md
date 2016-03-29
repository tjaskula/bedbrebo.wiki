# Journey 1, defining a domain

**The goal:** Introduce Domain Driven Desing, explore the domain using Event Storming, find Bounded Contexts, make up an Ubiquitous Language.

## Session 1 goal: Exploring the domain with Event Sourcing

*The session was held on 2nd of March 2016. Were present Julien, Guillaume, Dragos, David, Khang, Loic, Florian, and Me (Thomas)*

### EventStorming

This was the very first working session on the brand new projct called bedbredo. The domain is about online booking

> The domain is the "Bed and Breakfast Booking". The company BedBreBo has a web portal bedbrebo.com that allows users to book a B&B room available in the BedBreBo catalog. User can select geographical region, reservation date and check availabilities of rooms. Once the choice is made he can book the room. bedbrebo.com allows business customers to subscribe and manage their B&B offers. Each business customer can add to the portal as many B&B offers as they want. They can update the schedule, number of available rooms, and see what has been already booked.

You can read more about the domain [here](Domain)

The **Event Storming** is a nice technique for domain exploration through business events. I was the most experienced user on Event Storming in the group so I started by explaining how we will proceed and what is the expected outcome. If you want to know more about the technique I receommend reading the book from its founder Alberto Brandolini [Introducing EventStorming](https://leanpub.com/introducing_eventstorming). In short the goal is using the unlimited modeling area, some stickies and talk to business expert (which by default was me) to find what are the most important events from the business point of view. I was also a facilitator of the Event Storming so it was not always obvious which role I was playing at a given point in time.

So what is the event? An event is something that happenend in the past. We are mostly interested in events that have a business meaning. So they should always be named in the past. Like for example **OrderPlaced**.

No one knew how to start so I scotched the first sticky **OfferSubmitted**. Is this really an important event? Yeah, maybe, don't know yet, let keep on exploring. The important thing is that the rest of the group join in and starts exploring.

So question started. By whom the offer is submited? It's a cutomer that submits an offer. Yeah, so we should have first a customer. Maybe **CustomerSubscribed** will be the next important event? Ok, let's go on. So we have a concept of a *Business customer*. So maybe the business customer won't want his offer to be available stright away. **OfferPublished** seems like a reasonable next event.

The some exploration bring us to not a really usefull events like for example **OfferSaved**. This implies a CRUD approach that is stripped of any business meaning. More of them was **OfferSelected**, **OfferPaid** and **CalculatedUnitPrice**.

So the next step is to allow visitors of our site to book (make reservations) on the room offers from business customers. So the first interesting thing is to calculate a tariff, that will certainly depend on the rate that a business customer wants for a room and a period of the year and also the number of the reservation days. So **TariffCalculated** seems like a good event that will be followed by the fact that the visitor would pay for the reservation. So we would need to know if the visitor has payed for the reservation or not. Someone came up with the event **PaymentFailed** and **PaymentSucceeded**. This will be good for the start.

What to do if we don't want two visitors book the same room at the same time? How to deal with it? Maybe we should use some kind of "reservation pattern" so the first visitor that come, until the payment is not successful will disable the offer for 15 minutes. That sounds good. We need some kind of events for start and end. **BookingStarted** and **BookingExpired** seems good.

At the end the business customer may also a cancel his offer. **BookingCancelled** for the first draft will make it.

The last 5 minutes we started to define any Bounded Contexts (BC) that my appear. We found the following BC:

* Customer
* Payment
* Reservation
* Scoring

This is what we got :

<a href="img/IMG_1139.jpg" target="_blank"><img alt="EventStorming" src="img/IMG_1139.jpg" width=480 /></a>

### Conclusion

We just scratched the surface. For the whole list of events [look here](Events) and Ubiquitous Language [look here](Ubiquitous).

[@tjaskula](https://twitter.com/tjaskula)