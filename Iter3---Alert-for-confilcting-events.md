#  Iteration 3 - Alert for confilcting events
##### The user will be alerted if he will try to submit an event that collides with an existing event.

## Table Of Content
- [Team goals](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#team-goals)
- [Screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#screen-shots)
- [Team roles](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#team-roles)
- [Retrospective](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#retrospective)
- [Client review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#client-review)
- [Learned from lessons](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#learned-from-lessons)
- [Testing](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#testing)
- [Task Management](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#task-management)
- [Code review](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#code-review)
- [Estimation](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#estimated)
- [Application screen shots](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#web-application-screen-shots)
- [Next Iteration Planning](https://github.com/elchi28/Hostel-Harmony/wiki/Iter3#next-iteration)


# Team goals
Our main goal is that the client will get an alert for collision. 
When adding a new event, the system will check that there is no collision with any other event for the relevant staff/resident, including the caretaker (in case of needed caretaker).

**We also want to:**
- Implement Feasibility check (collision related)
- Finish calendar adjustments
- Improve blocked pages system
- Implement available caretakers
- Add feature for adding external forms
- Edit resident/staff personal data and events

# Screen shots of our Kanban

before:
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/Capture.PNG" width="872" height="324" />

after:
<img src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/canban.png" data-canonical-src="https://github.com/elchi28/Hostel-Harmony/blob/master/photos/canban.png" width="872" height="324" />


# Retrospective

### Process, Methods & Tools
- Angular2. 
- Visual Studio Code.
- Firebase.

### Velocity

- We have not completely finished implementing the calendar.
We made some changes to the calendar and it works great, there are little things that did not come into effect because we did not have enough time.

- We added more needed forms, according to client demands, and improved our design

- Check if there is conflict in adding an event and it works fine, stay check while adding guide to the system if conflict is created , and it will not be really effective because we do not have enough time to realize functionality

- In this iteration the development process was complicated for us and took significantly more time that the second iteration. We managed to finish about 80% . Some features in this iteration still have to be improved and developed. Overall this iteration was really challenging but we think that we coped with the challenges on our best side.

### Working as a team:

- View the iteration result. check what completed. Testing the iteration result and open issues on bugs. fixed the iteration result and make a list for iteration 4 

- In this iteration the team was divided into separate jobs, Each team member worked according to what was best in him And so it was the most effective.


### Product Status Now:
- We managed to read and write from the Fairbase. The design has improved. The customer is satisfied

### Preserve and improve points
#### Preserve :

- Take in individual needs, and try to assist

- Testing during development

- pushing changed to git as soon as they are ready, and not delaying it to the end of iteration.

- Very good teamwor Extensive progress in the past week.

#### improve :
- Working as a team, most of the time together, proved itself really well in all aspects and saved us a lot of time not deal with issues that related to under knowledge. If somebody got stuck - one of our team members gave him an extra hand. Also, coping with bugs and fixing then as a team was really useful to our development experience and to the progress of the project. Worse to mention - during the iterations we learned how to use search engines really well - now we can find answers to questions that we have much faster that before - because of the experience that we gained from this course


- Using testing tools(In order to enable to test our application we have used firebase and angular)

- Attentive to the customer (synchronizing with him all the time)

- Clear requirements

- Documention in code

## Client review

- Our client was very pleased with our progress and said that everything looks great,there are things that will not be implemented in conflicts Because we did not have enough time,he understood.


## Learned from lessons

- We divided all the tasks we needed to do to smaller parts, and the precise planning helped us to work throughout the iteration. It also helped us to stay more on time then last iteration. We worked very hard on the third iteration of the project, in order to make the most of it and achieve high achievements. We worked until the last minute and without interruption, in order to finish all the tasks in time and to find all the possible bugs.

## Testing
### We did some manual testings, such as:

_**Scenario 1**_

Edit resident/staff personal data:

* Seleced a staff from the menu
* Pressed on "Edit" button. all the sections became editable.
* Deleted personal info
* Pressed on "Cancel" button
* All the data returned to original data
* Pressed again on Edit and changed the data.
* Pressed on "Save" button.
* Data changed on page and in DB.

_On resident's profile, did the same with evaluation forms. its shows togther with personal data so it was in the same test_

_**Scenario 2**_

Cancel upload of a file 

* Selected a resident/staff at "Add a file" menu
* New popup apeared, with "select a file" button.
* Pressed on "select a file". a new window appeard, for selecting a file.
* Selected some generic file.
* Pressed "cancel"
* No file was upload to database.

_**Scenario 3**_

Upload a file to the system and delete it after upload

* Selected a resident/staff at "Add a file" menu
* New popup apeared, with "select a file" button.
* Pressed on "select a file". a new window appeard, for selecting a file.
* Selected some generic file.
* Pressed on "Upload"
* File was successfuly added to database.
* Selected user profile and saw the new file in "Files" section.
* Pressed on "Delete"
* File was deleted

_**Scenario 4**_

 alert for conflicting event
* Selected a resident on "Add an event" menu
* Entered event date with an hour that conflict with an existing event, and filled other sections
* Pressed on "submit an event"
* Got an alert, saying there is a conflict and what I want to do - Save it anyway or cancle.
* Pressed on "Cancle"
* Event was NOT added.

:heavy_check_mark: All tests were completed successfully :heavy_check_mark:


# Task management
- [link](https://github.com/elchi28/Hostel-Harmony/projects) to Kanban board

- [link](https://github.com/elchi28/Hostel-Harmony/milestone/3) to issues of current iteration - closed/open

## Code review
For code review please check out our [release](https://github.com/elchi28/Hostel-Harmony/releases/tag/v0.3) v0.3

## Estimated 
1 weeks
# Web Application screen shots
https://github.com/elchi28/Hostel-Harmony/wiki/Iter2--User-Management#web-application-screen-shots
# Next iteration
- Finish all the issues.
- Fix all the bugs.
- Finish designing the app.
- Send the app to the client.

[Iteration 4](https://github.com/elchi28/Hostel-Harmony/wiki/Iter4---Get-a-working-product) 