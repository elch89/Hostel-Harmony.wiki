## Development tools
* [Angular2](https://angular.io/)
* / Database - placeholder /
* [Google Calendar API](https://developers.google.com/calendar/)
* [Online SMS API](https://www.textlocal.com/integrations/api/) (just an example)
* [Firebase](https://console.firebase.google.com/) or [Heroku](https://www.heroku.com/)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Git/GitHub](https://github.com/)

## Description _(preliminary)_
We need to develop a tool that will enable the customer synchronize operations, resources, and personnel. The application should be available with full interface on a PC through web browser, and on a mobile with limited functionality.
### Main parts should be:
1. User management
2. Resource management
3. Configuration/Settings
4. Calendar operations
5. Business Logic
6. UI
#### 1. User management
Collect and store user-specific information, like:
* Username
* Real name
* Gmail account
* Additional details - possibly age and other personal data (if required)
* User type (admin, staff member, caregiver, resident, etc.)
* User privileges (apart from the basic set determined by user type)
* User-specific data (like flat allocation, treatments, special personal information)
* Communication details (phone number, uses Google Calendar or not, SMS preferences)
* General settings overrides (user-specific)
#### 2. Resource management
Collect and store resource information, like:
* Flats with additional flat-specific information, if any
* Treatment rooms
* Public locations
* General information given by hostel
#### 3. Configuration/Settings
All kinds of general system-wide settings, like:
* Web interface disconnect timeout
* ~SMS preferences~
* Gmail preferences
* ~Notification times~
* Synchronization settings
#### 4. Calendar operations
A framework for syncing events with Google Calendar API, responsible for:
* Assigning events for users
* ~Using google docs to enter event~
* Managing Goggle Calendar API
* Identifying overlapping events
#### 5. Business Logic
* Communicating new events with relevant caregiver or staff member
* ~Sending SMS with event notifications~
* Managing the resources and personnel
#### 6. UI
Communicating with the users:
* PC web interface for complete configuration and operations
* Mobile web interface for basic operations

## Risk management _(preliminary)_
|    Risk        |   Contingency plan   |
|-----------------|-----------------------|
|Understand Google Calendar API| further research online|
|Online usable SMS services that are free| Is optional, further research needed- low risk| 
|Team members reassigned, resulting less programming resources and setback in project planning| high- try to recover quickly|
|Customer expectations not reached, or over expectations| Make expectations clear with client|
|Problems with setting up team meeting or client meetings | set up a weekly schedule|
|Team member is not available for a long time | Try and keep some sort of communication with member|

## Coding conventions
Standard modular javascript conventions

## Initial diagram
![Project diagram](https://github.com/elchi28/Hostel-Harmony/raw/master/SE_project_diagram.png)
