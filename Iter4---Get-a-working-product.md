#  Iteration 4 - Final Touch
##### Finilize the website and deliver a working product

## Table Of Content
- [Team goals](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4#team-goals)
- [Screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#screen-shots-of-our-kanban)
- [Team roles](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#team-roles)
- [Retrospective](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#retrospective)
- [Client review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#client-review)
- [Learned from lessons](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#learned-from-lessons)
- [Testing](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#testing)
- [Task Management](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#task-management)
- [Code review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#code-review)
- [Estimation](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#estimated)
- [Application screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product#web-application-screen-shots)


# Team goals
Submit to the customer a finished product.
Explain how the product works, and make sure that all the information used for testing the product is replaced with the original customer data (login user, password...)

**We also want to:**
- improve the product design   
- add the "repeat event" to day view
- to replace the WebAPI key of firebase before we give the prodcut to the client
- to clear the code from all thing we do not need
- to check for final small bug 
- security 
- Testing
- add event to the calendar from the "add Event" form
- finish the User manual

**If there is time**
- to correct the order of the week from right to left

# Screen shots of our kanban
- before:
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/canban.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/canban.png" width="872" height="324" />

- after:
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/last-iter-capt.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/last-iter-capt.PNG" width="872" height="324" />


# Team roles
- to switch between the welcome header to the calendar user that we what to see his calendar - all
- to black the option to go back in the file from the url - all 
- clear all the testing code - all
- Improved Login Functionality: If an offline user tries to enter any path - it will refer to a Login page rather than a blank page - all
- design  - all

# Retrospective
### Velocity
- The transition between the types of view(week'day) caused problems in adding repeating events, but this was arranged by adding an HTML value
- We wanted to implement caretaker availability implementation, but we couldn't implement due to time limitations, risk was assessed and we decided not to implement it

Overall progress was very good and most of the iteration goals were done.
### Preserve and improve points
_**preserve**_
- Team work
- Testing while development and unit testing
**_improve_**
- Towards the end, because everyone writes code in another section and creates checks of its own, many pieces of code are created in comments or irrelevant.
In conclusion the team must add an ID to the checks , such as a name in the note or delete before you upload
- If possible, it is better to check each new piece of code separately instead of saving a lot exactly to the end
- Use more Automated testing
## Client review
Unfortunately, our client will not be at the project presentation day at the college. Nevertheless, we have already set a meeting with him a week later to explain the product.
Anyway we offered him to watch the product through firebase and try some of the latest version.
He was really pleased with the functionality of the product but asked to talk about the design a bit.
## Learned from lessons
Automation tools, which we did not get to use due to time limit. Gave us a good idea how to use them
## Testing
- final tasting to all functionality of the product (add event ,add staff, see calendar...) 
- 
### Testing Scenarios

_**Scenario 1**_

Add new recurring event

* Entered to "Add an Event" from
* Choose activity type "General". A new section appeard with frequency infromation.
* Filled frequency information (By month/week/day and time)
* Filled other required fields and pressed on Submit.
* Went to firebase database admin site - and checked that the data passes successfully.
* Checked also at the event of the residents - no new event added, just like we expected.
* Went to main page - all the recurring events appeard. 

_**Scenario 2**_

Edit evaluation form

* Seleced a resident from the menu
* Went to "Evaluation" section
* Pressed on "Edit" button. all the sections became editable.
* Deleted some fields
* Pressed on "Cancel" button
* All the data returned to original data
* Pressed again on Edit and changed the data.
* Pressed on "Save" button.
* Data changed on page and in DB.

:heavy_check_mark: All tests were completed successfully :heavy_check_mark:


# Task management
- [link](https://github.com/elchi28/Hostel-Harmony/projects) to Kanban board

- [link](https://github.com/elchi28/Hostel-Harmony/milestone/5) to issues of current iteration - closed/open

## Code review

For code review please check out our release [v1.0](https://github.com/elchi28/Hostel-Harmony/releases/tag/v1.0) 

## Estimated 
1 weeks
# Web Application screen shots
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic1.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic1.png" width="872" height="324" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic2.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic2.png" width="872" height="324" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic3.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic3.png" width="872" height="324" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic4.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic4.png" width="872" height="324" />

<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic5.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/pic5.png" width="872" height="324" />



# Project Summery
## Delivery
This project is delivered as following:
- Website is available at URL: https://hostel-harmony.firebaseapp.com

  _Note: Login is by user email and password that is delivered to client_
- Code and documentation is available in open source code website https://github.com/elchi28/Hostel-Harmony
## Retrospective
Our general retrospective points is as followed:
1. **Team work-** During project development we have learned how important is team work and good team work
   results good project. The main factor of good team work is working together on code physically and listening to 
   individual needs.  Helping one another in weak spots, and giving the maximum to help solve problem, is an important
   part of effective team work. 
   To sum up our team was very successful in executing the above
2. Research- Each team member realized how important it is using different tools online to solve coding problems.
   It might be a time consuming method, but it is a very effective learning method for us as software engineer students 
3. **Documentation -** Is a very integral part of our project, or any. Such as making coherent documentation on github pages
   helped us know what are the goals that are needed to be achieved in project lifetime.

   Another type of documentation is in code notes, which unfortunately was not implemented as good as expected. We 
   understand now how important it is for a good project.
4. **Client review -** We learned how important it is to keep a ongoing communication channel with the client, making sure
   standards and requirements are filled at the most effective way. Sometimes couldn't be done due to constraints of team 
   and client.
5. **GIT version control -** Overall a very important and helpful tool for our team work in the current project. it took us some time to get used to it, but eventually filled our expectations.
6. **Testing, testing and more testing... -** Due to time limitation, we didn't do enough testing as wanted. Our method was
   testing on development individually, was very helpful, but is not fault proof. But we understand how important it is 
   for a working program and lesson learned for future projects.
7. **Risk assessment -** Overall our primary risk assessment was accurate. During the project we encountered many setbacks 
   that effected our work flow. certain issues were resolved briefly or pushed to future iteration. One or more issues, 
   after considering importance, were canceled, this was expected to happen.  

To conclude, overall we are very satisfied with what we achieved in the project life cycle, and with this course sylabus.

We have learned a lot about:  team work value, better coding, and all the above points.

This project gave us good perspective on future work as software developers, preparing us for real life similar
projects. 
We used helpful tools and had a good experience with Agile programming methods simulating real life programming methods. 
**Overall - our satisfaction is very high from the course**