## Öga - Sprint 2 Progress Report

### Implemented Features
1. **Frontend**
* Create Question page (still developing in feature branch)
  * Implemented page where user can create a new question. User can move to map page and search for place and go back to question page with location information. Upon clicking submit, the question is posted to the server, with the content, author_id, and the target location.
* Map page
  * Implemented page with location search feature with Google Map to find place which question sender is interested in. The search results are focused on the vicinity of the user.
* Location Listener
  * Implemented a location listener component that can be attached to other components. The location listener recognizes user location change. When the change is significant (i.e. the distance travelled is above a certain threshold), it dispatches the change to store, and the server.
* Login Page
  * Implemented a login page where users can register as well.<br/>
2. **Backend**
* Profile Model
  * Contains fields User, ‘location_id’. Profile model has a OneToOne relationship with Django’s User model. Automatically created upon User creation.
* Question Model
  * Contains a DateTime field for ‘publish_date_time’, ‘is_answered’ boolean flag, ‘content’ and two ForeignKeys pointing to Location and User object respectively
* Answer Model
   * Contains ‘publish_date_time’ and ‘content’ field and two ForeignKeys pointing to User and Question object to form one-to-one and many-to-one relationships respectively
* Location Model
  * Contains ‘longitude’ and ‘latitude’ coordinate fields of type float, and string field ‘name’ to store location name.
  * Run tests to check if Location Model field types are correctly assigned and stored to database. 
* Views
  * Retrieve Question list from database based on user’s username
  * Retrieve Answer list from database based on question_id
* Registered admin page to backend<br/>
### Plans for Future Sprints
* Implement test cases for features implemented in ‘dev’ branch and achieve coverage metric of above 70%.
* Reach a consensus on the layout of Main page to either implement feed-like interface that displays all Q&A’s received in a given location range from user location or only display the user’s Q&A activity.
* Created a seperate Sign Up page, that checks password strength, and whether username is unique.
* Upon POST question and answer, generate push notifications to related users.
* Extend Profile model to contain fields like the number of questions asked, answered.
* Implement a separate content model with foreign keys pointing to Question and Answer objects. 
* Implement Log-in page and Main page with tests to check whether these pages operates successfully.
* Improve Question page with features that shows pictograms denoting each questions.
* Implement a fall back method to get user location when user turns browser’s location permission off.
* Create requirements.txt in backend to facilitate running on different machines.
 
### Main Difficulties
* Difficulties combining Django backend and ReactJS frontend together.
* Difficulties related with where to store pictograms of question and answer sets.
* Deciding what should be contained in each model, and what to seperate.

