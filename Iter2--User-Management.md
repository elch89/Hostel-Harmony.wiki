#  Iteration 2 - User Management 
In terms of - adding new user (resident/staff), adding new events/evaluation forms to relevant person

## Table Of Content
- [Team goals](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#team-goals)
- [Screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#screen-shots)
- [Team roles](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#team-roles)
- [Retrospective](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#retrospective)
- [Client review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#client-review)
- [Learned from lessons](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#learned-from-lessons)
- [Testing](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#testing)
- [Task Management](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#task-management)
- [Code review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#code-review)
- [Estimation](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#estimated)
- [Application screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#web-application-screen-shots)
- [Next Iteration Planning](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#next-iteration)


# Team goals
Our main goal is that the client will be able to add new users (resident/staff), add new events/evaluation forms to relevant person (users management).

**We also want to:**
- Integrate components
- Adjust calendar to client needs
- Finish login and Auth
- Implement Feasibility check
- Add events objects to calendar
- Integrate components 
- Improve design, using initial design from documentation
- Combine objects with database
- Transfer all forms successfully from the Database and vice versa

# Screen shots of our Kanban
before:

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" width="872" height="324" />

after:

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/kanban.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/kanban.PNG" width="872" height="324" />

# Team roles
- _**Elchanan**_ - More forms implementation, menu design, forms graphical design

- _**Wissam**_ - Finish login and auth

- _**Amit**_ - Adjust Calendar, graphical design

- _**Alon**_ - Server side code - implement database api, testing of DB-related issues, documentation


# Retrospective
### Velocity

* We had problems with extracting relevant data, without hashing, from firebase realtime database. 
We changed to firebase firestore, and now everything is working as expected.

* We started to adjust the calendar to client needs, with Concurrent events, but we have some problem with it. We will fix it and continue to adjust the calendar in the next iteration.

* We completed the the auth implementation and login page. We also blocked all pages except login to users who are not logged in, but we need to improve it because now it's showing blank page.

* Login page now shows an alert if the entered details are incorrect.

* We added more needed forms, according to client demands, and improved our design.

* Feasibility check implemention delayed to next iteration

* Other wanted issues were done as excepted.


### Preserve and improve points

-  _**Improve:**_

    - Documention in code

   - Working together (physically) more often - we found it quite useful, so we are going to work together more often.

- _**Preserve:**_

  - Take in individual needs, and try to assist

  - Testing during development

  - pushing changed to git as soon as they are ready, and not delaying it to the end of iteration.

## Client review

Our client was very pleased with our progress and said that everything is looking good and he's anticipating to our next iteration in order to give us more comprehensive review.

## Learned from lessons
* Testing - We learned about the importance of testing and about testing tools, which we will probally use at next iteration.

* Firestore Management - We learned from other teams more about firestore which gave us smoother move from Realtime Database.

## Testing
We created a testing component and a designated testing page. We are testing there mainly database functions and auth issues. Those checking included a check if the forms data is transferred successfuly to database and from database.
Those checks are mainly with prints to the console, to see if the data is legit.

### Testing Scenarios
We also did some manual testings, such as:

_**Scenario 1**_

Add new resident

* Filled "new resident" form.  
* Left few mandatory field blank and tried to submit.
* Submit button was not clickable and we got a red line saying what's wrong. Then we filled all the mandatory fields, and clicked on submit again.
* Went to firebase database admin site - and checked that the data passes successfully.
* Pressed on all the roll-down menus, to see if the new resident appears in the residents name.

_**Scenario 2**_

Add new staff

* Filled "new staff" form.  
* Left few mandatory field blank and tried to submit.
* Submit button was not clickable and we got a red line saying what's wrong. Then we filled all the mandatory fields, and clicked on submit again.
* Went to firebase database admin site - and checked that the data passes successfully.
* Pressed on all the drop-down menus, to see if the new staff appears in the staff name.

_**Scenario 3**_

Add new Event

* Select a staff/resident at the "new event" drop-down menu.
* Filled "new event" form.  
* Left few mandatory field blank and tried to submit.
* Submit button was not clickable and we got a red line saying what's wrong.
* We filled all the mandatory fields, and clicked on submit again.
* Went to firebase database admin site - and checked that the relevant staff/resident events got updated with the new event.

_**Scenario 4**_

Add new evaluation form

* Filled evaluation form for a resident.  
* Left few mandatory field blank and tried to submit.
* Submit button was not clickable. Then we filled all the mandatory fields, and clicked on submit again.
* Went to firebase database admin site - and checked that the data relevant resident evaluation forms got updated with the new evaulation.

:heavy_check_mark: All tests were completed successfully :heavy_check_mark:

# Task management
- [link](https://github.com/elchi28/Hostel-Harmony/projects) to Kanban board

- [link](https://github.com/elchi28/Hostel-Harmony/milestone/3) to issues of current iteration - closed/open

## Code review

For code review please check out our [release](https://github.com/elchi28/Hostel-Harmony/releases/tag/v0.2) v0.2

## Estimated 
2 weeks

## Our [Working site](https://hostel-harmony.firebaseapp.com/login)

# Web Application screen shots

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/login.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/login.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu1.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu1.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu2.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu2.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu3.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/menu3.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/eval.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/eval.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/event.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/event.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/newRes.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/newRes.PNG?raw=true" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/newStaff.PNG?raw=true" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/newStaff.PNG?raw=true" />

# Next iteration
[Iteration 3](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3---Alert-for-confilcting-events)