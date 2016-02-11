# The domain

## Business requirements:

* A business customer can add B&Bs offers
* A B&B offer have a title, description, localization address, rooms, capacities and prices, schedule with availabilities of rooms
* A business customer can at any time connect to the portal to manage his offers:
	* change title and description
	* publish/unpublish offer so it's visible or not by users
	* see all upcoming bookings
	* cancel bookings
	* display information about person that has booked a room
	* change availabilities
* A user can browse for available B&B offers according to the geographical region and availability date
* A user can book a room and be redirected to the payment service
* Confirmation is sent to the user whether the payment has been accepted or rejected
* User can access his private space to see all the booking he has made
	* cancel it
	* change dates
	* change number of booked rooms
	
***

# Defining the Ubiquitous language

This exploration phase will be lead through the series of the workshops called the Event Storming. It will allow to learn the business rules, how the business works, etc.

Tasks:   
- Speak to the business expert and listen how he talks about the domain. 
- What verbs and nouns are used? Ask questions about the domain.
- What kind of behaviour do you see ? What are the business rules ? What are the business goals.
- According to the requirements what are the main concept a user may identify : `User?`
- What questions may arise ?

Output:
The take away from this should be the list of business events, concepts of aggregates, commands

***

# Defining sub-domains and Bounded Contexts (BC)

It is primordial to define Bounded Context (BC) correctly. Each BC should match 1:1 to the sub-domain but it's not mandatory.

Tasks:  
- Go to the witheboard and define what are different sub-domain, what might be the BC
- How they realte to each other? How they are connected?
- What kind of relationship do they play? Partnership? Upstream/Donwstream?

Output:  
The list of subdomains, connections, relationship

***

# Define the Context Map (contracts)

Another very important topic is to define the contracts between different BC. 

Tasks:  
 - Contracts are the commands, events and end-points that are used in the application. Let's first concentrate on the commands. Commands are usually triggered by user actions. Again looking at the business requirements we can identify the following commands.

Output:  
A list of commands and event that are shared between Bounded Contexts. 

***

# Commands, events and queries

The name of the command should clearly reflect its context and its intent thus don’t be shy and use long names where necessary. The payload of a command should only contain the bare minimum of information that is needed that the target of the command can execute it successfully. In certain circumstances this can mean that no payload at all is needed since the name of the command already implies everything. The more unnecessary data we add to the payload of a command the more confusion we might cause. Keep your commands focused. The more explicit they are the easier it is to validate them and make sure that they do not violate business constraints.

The name of the query should identify the context and intent of the user or application. It can start with the `Get` keyword.