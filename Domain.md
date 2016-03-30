# The domain

This section describes the domain of bedbredo.com.

## Overview of the system

bedbredo.com plans are to deliver a system that will enable customers to plan and manage home or flat rentings for Bed & Breakfest. Two kinds of renting is available. The standalone renting is when the entire home or flat is booked. Bed & Breakfest renting is when each room may be booked by a different person. For Bed & Breakfest we can have several payed options like breakfest, lunch and diner, etc. The customer will be able to:

* Create a lodging offer and define the carachteristics of that lodging.
* Manage the bookings and payments for his lodging offer.

The system should be multi-tenant and cloud-hosted. The business customers will need to register with the system before they can create and manage their renting offers.

## Business requirements

### Registration

Users of the site must register and create a personal online profile before using the site. Every property is associated with a host whose profile includes recommendations by other users, reviews by previous guests, as well as a response rating and private messaging system.

### Booking a lodging

The Guest is listing available lodging offers. When he find something of interest, he put in a booking request. The system creates a booking request to manage the booking and payments. The booking request may contain one or more booking options. The sysem manages to not overbook the lodging offers, i.e. to not allow several people to book for the same period of time. 

The *reservation* is a temporary reservation of one or more lodging spaces. When a Guest starts the process of booking, the system creates a reservation for the lodging for that period of time. The lodging is then unavailable for booking to other Guests. The reservation is held for 15 minutes during which time the guest can complete the booking process and make the payment. If the guest doesn't pay within the 15 minutes period, the system deletes the reservation and the lodging becomes available for other guest to book.

The Guest can subscribe to the waiting list if he is interested to book for the same period of time. If aleady booked lodging offer reservation was cancelled the interested Guest will be invited to confirm his interest and pay.

### Creating a lodging offer

A Host can add B&Bs lodging offers. The Host specifies the kind of lodging offer. The standalone lodging offer may be booked by one person. The standalone lodging offer is generally renting the whole house or a flat. On the other hand the B&B offers generally have several rooms to choose from. Different rooms can be booked by different people. The listing will not go live until the user is ready to publish. The Host may define periods of time the lodging offer is available for booking and also the price he wants for the booking at each period. Pricing can be determined by the user. Users can charge different prices for nightly, weekly, and monthly stays as well as seasonal pricing.

The Host can also add several paid options:
* Breakfest
* Lunch
* Dinner
* Location of sheets and pillows
* Cleaning

A B&B offer have a title, description, localization address, rooms, capacities and prices, schedule with availabilities of rooms  
A Host can at any time connect to the portal to manage his offers:

* change title and description
* publish/unpublish offer so it's visible or not on bedbredo.com website
* see all upcoming bookings
* cancel bookings
* display information about person that has booked a room
* change availabilities

### Browsing bedbrebo.com catalog

All published lodging offers are available to Guests for booking. A Guest is able to:
* browse for available B&B offers according to the geographical region and availability date
* book a room and be redirected to the payment service
* confirmation is sent to the user whether the payment has been accepted or rejected
* User can access his private space to see all the booking he has made
	* cancel it
	* change dates
	* change number of booked rooms

## Bounded contexts (BC)

BedBreBo has the following Bounded Contexts:

* Offer Management
* Scoring
* Payments
* Bookings

Note: The Booking BC deals with bookings, reservation, payments and registration

### Bookings Bounded Context

Different scenarion has to be considered. 

Scenario 1: The one we can consider here is when a Guest tries to book a lodging offer. The system must:
* Check the lodging offer is available for th given period of time.
* Record details of booking.
* Update the booked period of time for a lodging offer.

TODO: Update schema with different available implementations