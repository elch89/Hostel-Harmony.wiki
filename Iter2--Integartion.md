#  Iteration 2 -Users Management 

## Table Of Content
- [Team goals](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#team-goals)
- [Screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#screen-shots)
- [Team roles](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#team-roles)
- [Retrospective](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#retrospective)
- [Client review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#client-review)
- [Learned from lessons](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#learned-from-lessons)
- [Testing](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--Integartion#testing)
- [Task Management](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#task-management)
- [Code review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#code-review)
- [Estimation](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#estimated)
- [Application screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#web-application-screen-shots)
- [Next Iteration Planning](https://github.com/elchi28/Hostel-Harmony/wiki/Iter2-Integartion#next-iteration)


# Team goals
- Integrate components
- Adjust calendar to client needs
- Finish login and Auth
- Feasibility check
- Add events objects to calendar
- Integration of components 
- Improve design, using initial design from documentation
- Combine objects with database
# Screen shots
before:

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" width="872" height="324" />

after:

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/kanban.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/iter2-screenshots/kanban.PNG" width="872" height="324" />

# Team roles
- _**Elchanan**_ - More forms implementation, menu design, forms graphical design

- _**Wissam**_ - Finish login and auth

- _**Amit**_ - Adjust Calendar, graphical design

- _**Alon**_ - Server side code - implement database api, documentation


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

   - Working speed - we need to pace up in the next Iterations, and we are going to work together (physically) to improve that.

- _**Preserve:**_

  - More working together as a team, coding together physically. We preserved it from last iteration and we need to keep it.

  - Take in individual needs, and try to assist

  - Testing during development

  - pushing changed to git as soon as they are ready, and not delaying it to the end of iteration.

## Client review

## Learned from lessons
* Testing - We learned about the importance of testing and about testing tools, which we will probally use at next iteration.

* Firestore Management - We learned from other teams more about firestore which gave us smoother move from Realtime Database.

## Testing
We created a testing component and a designated testing page. We are testing there mainly database functions and auth issues. Those checking included a check if the forms data is transferred successfuly to database and from database.

# Task management
- [link](https://github.com/elchi28/Hostel-Harmony/projects) to Kanban board

- [link](https://github.com/elchi28/Hostel-Harmony/milestone/3) to issues of current iteration - closed/open

## Code review

For code review please check out our [release](https://github.com/elchi28/Hostel-Harmony/releases/tag/v0.2) v0.2

## Estimated 
2 weeks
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
[iteration 3 -Extra Feats.](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3-Extra-Features)