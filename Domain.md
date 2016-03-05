# The domain

This section describes the domain of bedbredo.com.

## Overview of the system

bedbredo.com plans are to deliver a system that will enable customers to plan and manage home or flat rentings for Bed & Breakfest. Two kinds of renting is available. The standalone renting is when the entire home or flat is booked. Bed & Breakfest renting is when each room may be booked by a different person. For Bed & Breakfest we can have several payed options like breakfest, lunch and diner, etc. The customer will be able to:

* Create a rent offer and define the carachteristics of that rent.
* Manage the bookings and payments for his rent offer.

The system should be multi-tenant and cloud-hosted. The business customers will need to register with the system before they can create and manage their renting offers.

## Business requirements

### Booking a rent offer

A business customer can add B&Bs rent offers. The business customer specifies the kind of rent offer. The standalone rent offer may be booked by one person. The standalone rent offer is generally renting the whole house or a flat. On the other hand the B&B offers generally have several rooms to choose from. Different rooms can be booked by different people.  
The business customer may define periods of time the offer rent is available for booking and also the price he wants for the booking at which period.

The business customer can also add several paid options:
* Breakfest
* Lunch
* Dinner
* Location of sheets and pillows
* Cleaning

The sysem manages to not overbook the rent offers, i.e. to not allow several people to book for the same period of time. The booker can subscribe to the waiting list if he is interested to book for the same period of time. If aleady booked rent offer reservation was cancelled the interested booker will be invited to confirm his interest and pay.

### Creating a rent offer

A B&B offer have a title, description, localization address, rooms, capacities and prices, schedule with availabilities of rooms  
A business customer can at any time connect to the portal to manage his offers:
	* change title and description
	* publish/unpublish offer so it's visible or not on bedbredo.com website
	* see all upcoming bookings
	* cancel bookings
	* display information about person that has booked a room
	* change availabilities

### Browsing bedbrebo.com catalog

All published ren offers are available to bookers for booking. A booker is able to:
* browse for available B&B offers according to the geographical region and availability date
* book a room and be redirected to the payment service
* confirmation is sent to the user whether the payment has been accepted or rejected
* User can access his private space to see all the booking he has made
	* cancel it
	* change dates
	* change number of booked rooms

## Bounded contexts (BC)

After the [session 1](Journey1) the following bounded contexts has been found:
* Customer
* Scoring
* Payments
* Reservation

Notes: Customer BC should be named Offer Managment Bounded Context, Reservation should be named Bookings Bounded Context. The Booking BC would deal with bookings, reservation, payments and registration

### Bookings Bounded Context

Different scenarion has to be considered. 

Scenario 1: The one we can consider here is when a booker tries to book a rent offer. The system must:
* Check the rent offer is available for th given period of time.
* Record details of booking.
* Update the booked period of time for a rent offer.

TODO: Update schema with different available implementations