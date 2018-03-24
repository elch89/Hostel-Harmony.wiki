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
### The main parts should include:
* User management
* Resource management
* Configuration/Settings
* Calendar operations
* Business Logic
* UI
#### User management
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
#### Resource management
Collect and store resource information, like:
* Flats with additional flat-specific information, if any
* Treatment rooms
* Public locations
#### Configuration/Settings
All kinds of general system-wide settings, like:
* Web interface disconnect timeout
* SMS preferences
* Gmail preferences
* Notification times
* Synchronization settings
#### Calendar operations
A framework for syncing events with Google Calendar API, responsible for:
* Assigning events for users
* Managing Goggle Calendar API
* Identifying overlapping events
#### Business Logic
* Communicating new events with relevant caregiver or staff member
* Sending SMS with event notifications
* Managing the resources and personnel
#### UI
Communicating with the users:
* PC web interface for complete configuration and operations
* Mobile web interface for basic operations

## Risk management _(preliminary)_
* Check and understand Google Calendar API
* See if online SMS services are usable, and whether they're free

## Coding conventions
TBD

## Initial diagram
![Project diagram](https://github.com/l-0-l/Hostel-Harmony/raw/master/SE_project_diagram.png)
