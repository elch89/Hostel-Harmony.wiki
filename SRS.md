# SRS - Software Requirements Specification
|Project name:  |Hostel Harmony|
|----------|-----------|
|Team: | [elchi28](https://github.com/elchi28),  [AlonSchwartz](https://github.com/AlonSchwartz),  [amitJas](https://github.com/amitJas),  [wisamsalame1](https://github.com/wisamsalame1)|
# Table of Contents
1.  [Introduction](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#introduction)

 1.1  [Purpose](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#goal)

 1.2  [Scope](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#scope)

 1.3  [Glossary](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#glossary)

 1.4  [Overview](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#overview)

2. [Use cases](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#use-cases)

 2.1 [Actor & Stakeholder Table](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#actor--stakeholder-table)

 2.2 [Main Use-case Diagram](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#main-use-case-diagram)

 2.3 [UC1](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#uc1)

 2.4 [UC2](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#uc2)

3.  [User Stories](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#user-stories)

4. [System Requirement Specification](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#system-requirement-specification)

 4.1 [Functional Requirement](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#functional-requirement)
 
 4.2 [Non-functioanl Requirements](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#non-functional-requirements)
 
5. [Security Requirements](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#security-requirements)

6. [Prototype & Risk Status](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#prototype--risk-status)
 
7. [User Interface Prototype](https://github.com/elchi28/Hostel-Harmony/wiki/SRS#user-interface-prototype)




### [SRS-Review-Summary](https://github.com/elchi28/Hostel-Harmony/wiki/SRS-Review-Summary)

## Introduction
### Goal

Hostel Harmony is a web application with the main goal of synchronizing meeting and schedules for Hostel Kotteb residents(about 30 people) and staff members. 
Schedules to sync are divided to three different types: 
* Staff
* Hostel
* Residents (mostly individual)

The app will use a google calendar API, for assigning a schedule. And a form service will be implemented by team members, where staff will fill in details of meetings and appointments. 
Notes: 
* System should be ready to be adjusted in future to residents use as well.
* At the first stages of the project, data base changes will be open to the administrator only.    
The environment of work is any platform that fits the environment of web applications.

The app will have two different interface modes- administrator and staff member or Resident's caretaker.

Hostel Harmony is presented to solve synchronization problems of residents meetings or medical appointments with the schedules of the hostel and the staff members, making sure that meetings do not collide with one and other or with hostel general weekly schedule. It is important to understand that the system does not provide assurance that all appointments made by users will be when they want them to happen.
Requests will be pending on availability of staff members  and general schedule of the institute.

A similar product that provides services is- googles different provided services that fill the same goals.
This product will be more accessible to the hostels staff members, and will provide a more unified way of schedule synchronizing.
Documentation will be provided according to SE course specifications, and on lower level will be provided to the client. 
  
### Scope
_**System includes:**_
* The Hostel Harmony web app
* Development team
* Users- staff (and residents) 
* Client- a staff member

_**Features:**_

Using existing interface such as calendar API and a form service implemented by development team, provides proper synchronizing and hopefully a fail proof system due to build similar to existing reliable apps.

Different levels of program interface according to users role in the organization(administrator, staff etc.).  

### Glossary

**_User-_** Any staff members of Hostel Kottev

**_Resident's caretaker-_** A personal caretaker of a specific resident, responsible for a resident being and private schedule. A user

**_Administrator-_** A individual with the exclusive permissions in the built system

**_Client-_** Hostel Kottev's specific representative, and administrator of the hostel

**_Resident-_** A resident of the hostel with a certain mental, sometimes health, condition. taken care of by staff


### Overview
Use cases will be provided, and system functional / none functional specifications and requirements.
Will allow a better understanding of the system.
UI prototype is preliminary and shows one of the use-cases.  

## Use cases
### Actor & Stakeholder Table
||  Actor  |      Goals        |
|-|---------|-------------------|
|1.|  Administrator  |A staff member authorized to Accept or Deny requests and set schedules of all hostel residents  |
|2.| Staff members  | Submit a request and view a resident's schedule or general hostel schedule |
|3.| Resident's caretaker | Submits a request to a specific resident |
|4.| Data base |Keep record of requests entered              |
|5.| Google calendar   |An API for managing schedules of residents       |
||Stakeholders |Team of programmers working on Hostel Harmony web app for SE course|
|||Residents getting a schedule  |
### Main Use-case Diagram
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/MainUC-V2.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/MainUC.PNG" width="672" height="524" />

### UC1
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/UC1.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/UC1.PNG" width="672" height="472" />

|  Subject |   Description        |
|---------|-------------------|
| Scenario Name | Viewing schedules |
|  Main Actor  | Staff member|
| Goal	|View Schedules of all the relevant residents|
| Scope	| Staff Members, Calendar, Database|
| Description| A Staff member will be able to view the schedule of all the resdient that under his care |
| Trigger| Staff member entered to  "View residents' diary" section |
|Prerequisites | Staff member entered the web app |
| Successful Completion Conditions| schedule of relevant resident appeared on screen |
|Failure End Conditions| schedule of relevant resident didn't appeared on screen |
| Scenario Major Success| 1) Staff member presses "View residents' diary" <br> 2) selects specific resident <br> 3) the resident's schedule appears on screen |
|Extensions (errors) | Connectivity issues while trying to select a resident OR loading the relveant schedule failed |
| Alternative Scenario |1) Staff member looks at the backup file <br> 2) looks at the previously printed schedule|

### UC2
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/UC2.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/UC2.PNG" width="672" height="524" />


|  Subject |   Description        |
|---------|-------------------|
| Scenario Name | Submit a Request|
|  Main Actor  | Resident's caretaker  |
| Goal	| Submit a meeting request|
| Scope	| Resident's caretaker, Database|
| Description| A Resident's caretaker will be able to submit a meeting request|
| Trigger	| Resident's caretaker entered to "Submit a Request" section |
|Prerequisites | None  |
| Successful Completion Conditions| Resident's caretaker got a confirmation message |
|Failure End Conditions | Resident's caretaker did not got a confirmation message |
| Scenario Major Success| 1) Resident's caretaker pressed "Submit a Request" at the web-app <br> 2) enters the residents personal information <br> 3) submits his requests <br> 4) passes feasibility check <br> 5) the system will add the event to the diary <br> 6) gets an confirmation message |
|Extensions (errors) | Connection issues while trying to submit a request OR Integrity check fails |
| Alternative Scenario | Speak with Manager |

## User Stories
||  User Story  |      Short Description        |
|-|---------|-------------------|
|1|  Viewing Meetings |  As a Staff Member, I would like to view all the meetings of the my residents in one place so I could manage their's schedule more efficiently    |
|2| Submitting Requests  | As a Staff Member, I would like to have a message about concurrent events, so I won't appoint a meeting that overlaps a different one
|3|  Add Residents |  As a Manager, I would like to be able to add residents from the database, so I will be able to keep the database up to date            |
|4|  Edit Residents/Staff Info |  As a Manager, I would like to be able to edit Residents/Staff info such as personal info and if he's an active member, so I will be able to keep the database up to date            |
|5|  Submit a Request  |  As a Resident's caretaker, I would like to submit a request at the easiest way possible, so I could have more time for my resident |

## System Requirement Specification

### Functional Requirement:

- Administrator module
- User Module
- Meeting submission Module

The functionality of each module is as follows:

 ### Administrator module:
1. He can view the resident administration division of the hostel and also view and edit the notice boards
2. Edit the details of the resident and staff, and modify the resident records
3. Add residents and staff


### User Module
1. It allows the different users to access the meeting submission form.
2. View private and general schedule 


### Meeting submission Module
This section provides a form to the staff member which can be filled by him ,and a copy of the filled page can be taken in the printed form. 


## Non-functional Requirements


1) The software shall support use of multiple users at a time.
2) In addition there will be no collision of events for the same resident or staff
3) There are no other specific performance requirements that will
affect development
4) The system shall be ready to be adjusted in future to resident's use as well
5) At the first stages of the project, data base including- personal details, hostel and staffs schedule changes will be open to the administrator only
6) When a meeting requires that resident needs to be accompanied by caretaker is submitted into a form, software should check if there is an available caretaker and alert if there is no caretaker available
7) Schedules should be presented in a weekly display  

## Security Requirements

Some of the factors that are identified to protect the software from
accidental or malicious access, use, modification, destruction, or
disclosure are described below. Keep specific log or history data sets
1) Assign certain functions to different modules
2) Restrict communications between some areas of the program
3) Check data integrity for critical variables

## Prototype & Risk Status
Prototype preliminary , due to delay in meeting client.
 Important: The prototype UI is very similar to mobile app, and will be adjusted to web app interface.
 It is built that way for the desirable mobile interface of the software.

### Risk status:
| Risk | Status |
|------|--------|
|Understand Google Calendar API| Unchanged |
|Online usable SMS services that are free| Canceled | 
|Team members reassigned, resulting less programming resources and setback in project planning| solved |
|Customer expectations not reached| Expectations clarified|
|Problems with setting up team meeting or client meetings | Unchanged |
|Team member is not available for a long time | Unchanged |
Risk table:[link](https://github.com/elchi28/Hostel-Harmony/wiki/Inception---Planning#risk-management-preliminary)

## User Interface Prototype
### Link to prototype build on Angular - preliminary -

open to changes: https://proto-429ce.firebaseapp.com

### Login screen

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/MainScreen.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/MainScreen.PNG?raw=true" width="356" height="449" />


### Menu 

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/afterLogin.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/afterLogin.PNG?raw=true" width="356" height="449" />


### Add Event 

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/addEvent.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/addEvent.PNG?raw=true" width="356" height="449" />

### View Diary 

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/viewDiary.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/viewDiary.PNG?raw=true" width="356" height="449" />
