# Software Design Specification


## Introduction

In this document we will describe in detail the software architecture and design of our project. We will provide several views of the system design to facilitate communication and understanding of the system. 

### Document goals

* To show the main classes in our project
* To make system structure clear, so we can proceed on implementing swiftly
* To start planning our system according to the SRS, and try to see if our SRS is right
* To make sure our design is modular 

### Product Capabilities

* **Adding Users** - The admin will be able to add new Staff members or new residents
* **Adding Events** - Will be able to add event requests. In case of a successful feasibility check, it will be added as a meeting to schedule.
* **Collision Detection** - Will be able to detect collision events (Feasibility check).
* **Caretaker Availability** - Will be able to detect events that required a caretaker, but there is no caretaker available (Feasibility check).
* **Schedule review** - Will be able to show user's schedule 
* **User Friendly** - Our app would be easy to use with simple interface, so in the future the residents will be able to use it also.
* **Validation that the user is human** - we will use google's authentication or reCAPTCHA.
* **Speedy Response** - We will use Angular with components, so switching pages will take less then 2 seconds.

## UML Modeling

### Deployment Diagrams

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/deploy.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/deploy.PNG?raw=true" width="672" height="524" />

The client connects via web browser to the web server and gets the web interface of the app.
The app has an access to the database, and there it has two options: 
1) Hostel database
2) the calendar database


### CRC Cards
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/CRC.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/CRC.PNG?raw=true" width="672" height="524" />

The three main classes of our app is Menu, Calendar and Form, therefor we decided to select them for this section. 
The CRC cards represents the responsibility and collaborations of each one.
 
 ### UML diagram 
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/uml%20(2).png?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/uml%20(2).png?raw=true" width="672" height="524" />

### State Chart

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/statechart.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/statechart.PNG?raw=true" width="672" height="524" />

This chart represents the scenario of adding an event to the system. 
After login, the user chooses at the menu to add event, and enters all the relevant data about this event.
After that, there is a feasibility check - to confirm that this event doesn't overlaps any other event.
If a caretaker needs to take part at the event, the feasibility check that there is a caretaker available.
In case the check was successful - the user will be asked if he's done or he wants to add another event and starts over or moving to the menu (according to the user's choice) .

In case the check was unsuccessful - the user will be moved back to "add event".

## Persistence

We will use firebase servers for storing:
* personal information of the staff and residents
* Meetings

When a user submitting an event, the database is synchronized with the server and keeps the data up-to-date. 

## Non-functional Requirements

Some of the factors that are identified to protect the software from accidental or malicious access, use, modification, destruction, or disclosure are described below. Keep specific log or history data sets

### There will be no collision of events for the same resident or staff -
As displayed at the statechart, we have a feasibility check that ensures there is no collision. 

### When a meeting requires that resident needs to be accompanied by caretaker, software should check if there is an available caretaker -
The feasibility check checks this part as well.

### Security -
We will base on firebase security. Their servers are secured and have they have secured authentication. 

## Risk management

|    Risk   |Severity (1-3)| Probability (1-3)  | Prevention Plan|   Contingency Plan   | Risk Status |
|-----------|--------------|--------------------|----------------|----------------------|-------------|
|Understand Google Calendar API|3|1|further research online|Use a different calendar |Unchanged|
|Online usable SMS services that are free|NA|NA|NA| Is optional, further research needed- low risk| Canceled
|Team members reassigned, resulting less programming resources and setback in project planning|3|3|| try to recover quickly|solved|
|Customer expectations not reached, or over expectations|2-3|1|Make expectations clear with client and show him a our progress on regular basis| Ask for clarification and make changes accordingly   | Unchanged|
|Problems with setting up team meeting or client meetings |3|2|set up a weekly schedule and keep updating on regular basis | discuss via mails, Skype, phone, conference calls | Unchanged|
|Team member is not available for a long time |3|1|Try and keep some sort of communication with member | Make adjustments as we were one member less| Unchanged |

