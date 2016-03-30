# Discovering the domain

Here are some steps that will help you to discover the domain of bedbredo.com

## Defining the Ubiquitous language

This exploration phase will be lead through the series of the workshops called the Event Storming. It will allow to learn the business rules, how the business works, etc.

Tasks:   
- Speak to the business expert and listen how he talks about the domain. 
- What verbs and nouns are used? Ask questions about the domain.
- What kind of behaviour do you see? What are the business rules? What are the business goals.
- According to the requirements what are the main concept a user may identify : `User?`
- What questions may arise?

Output:
The take away from this should be the list of business events, concepts of aggregates, commands

***

## Defining sub-domains and Bounded Contexts (BC)

It is primordial to define Bounded Context (BC) correctly. Each BC should match 1:1 to the sub-domain but it's not mandatory.

Tasks:  
- Go to the witheboard and define what are different sub-domain, what might be the BC
- How they realte to each other? How they are connected?
- What kind of relationship do they play? Partnership? Upstream/Donwstream?

Output:  
The list of subdomains, connections, relationship

***

## Define the Context Map (contracts)

Another very important topic is to define the contracts between different BC. 

Tasks:  
 - Contracts are the commands, events and end-points that are used in the application. Let's first concentrate on the commands. Commands are usually triggered by user actions. Again looking at the business requirements we can identify the following commands.

Output:  
A list of commands and event that are shared between Bounded Contexts. 

***

## Commands, events, queries and Process Manager

**Command:** The name of the command should clearly reflect its context and its intent thus don’t be shy and use long names where necessary. The payload of a command should only contain the bare minimum of information that is needed that the target of the command can execute it successfully. In certain circumstances this can mean that no payload at all is needed since the name of the command already implies everything. The more unnecessary data we add to the payload of a command the more confusion we might cause. Keep your commands focused. The more explicit they are the easier it is to validate them and make sure that they do not violate business constraints. Generally commands originate either from the UI as a result of a user initiating a request, or from a process manager when the process manager is directing an aggregate to perform an action.  
A single recipient processes a command. A command bus transports commands that command handlers then dispatch to aggregates. Sending a command is synchronous but it can be executed in an asynchronous operation with no return value.

**Query:** The name of the query should identify the context and intent of the user or application. It can start with the `Get` keyword.

**Event:** An event, describes something that has happened in the system, typically as a result of a command. Aggregates in the domain model raise events. Multiple subscribers can handle a specific event. Aggregates publish events to an event bus; handlers register for specific types of events on the event bus and then deliver the event to the subscriber.

**Process manager:**. a process manager is a class that coordinates the behavior of the aggregates in the domain. A process manager subscribes to the events that the aggregates raise, and then follow a simple set of rules to determine which command or commands to send. The process manager does not contain any business logic; it simply contains logic to determine the next command to send. The process manager is implemented as a state machine, so when it responds to an event, it can change its internal state in addition to sending a new command.