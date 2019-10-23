# Öga Design and Planning  
### Document Revision History
``` Rev. 1.0 2019-10-19 - initial version ```

## System Architecture
### MVC model
The Model–view–controller design pattern of öga is shown below. The MVC has a total of 7 views and 5 models.  
[[images/mvc-design.png]]

### Model
The Entity-relationship diagram of öga is shown below. The relationship between entities (models) is depicted using Crow Foot Notation and the attributes of each entity is listed in the rectangle. The service allows mapping of multiple questions to a single location, as well as multiple answers to a single question.  
[[images/ER-diagram.png]]

### View
The User Interface for the view design of öga is shown as follows. Details on the functionality and requirements for each view is described below. 
![ui_sketch](https://github.com/swsnu/swpp2019-team15/blob/master/ui_mockup_1_0_0.png)

**Functionality & Requirements for each page:**<br/>
Login Page → /login/
* User logs in by entering ‘username’ and ‘password’ inputs
 
Main Page → /main/
* Two tabs: `My Questions`, `A Question For You`
* User clicks + button to ask a question and gets navigated to Asking Page
* User clicks on a received answer to rate the answer and gets navigated to Detail Page
* Displays latest notifications for received questions
* User clicks on a question in notification list to answer a question and gets navigated to Answering Page
* Future implementation: Main page displays a feed of recent questions and answers located within a range of the current user’s location.
 
User Info Page → /main/username/
* Displays total number of questions asked, answered, and number of likes received.  
* User clicks on photo to change profile picture
* Future implementation: Based on user question and answer history, display achievements.
 
Detail Page → /main/questions/<int:question_id>/detail/
* Displays the question and answer
* User clicks on the `Like` or `Dislike` button to upvote or downvote the answer and clicks `RATE` to submit the rating. 
 
Asking Page → /main/username/ask/
* Displays a panel of pictograms for user to select the type of question to ask
* Each pictogram corresponds to a predetermined question
* When user clicks a pictogram, a preview of the question to be submitted is displayed below the panel
* User clicks on the location arrow to select a location and gets navigated to the map page
* User clicks ‘submit’ button to submit the question or X button to return to main page
 
Answering Page → /main/username/questions/<int:question_id>/answer/
* Displays the question for the user to answer and a panel containing different Answer options
* User selects an answer from the panel of ‘Pictograms’, ‘Sliders’ or ‘Steppers’
* User clicks on the `Submit` button to submit the question or X button to return to main page
* User clicks on the target location in the question to view the location and gets navigated to the Map page
 
Map page → /main/questions/map/
* When the user is navigated from 'Question mode', user types location into the search bar to select a location on the map
* When user is navigated from 'Answer mode', user can view a map of current location with markers depicting recent questions asked by other users
 
### Controller
[[images/controller-diagram.png]]
 
 
## Design Details
### Frontend Design
**Fronted Components**
[[images/frontend-components.png]]
 
**Frontend Algorithms**<br/><br/>
**Components**<br/>
MapSearchBox : Text Input that uses underlying GoogleMaps API to focus search results in nearby areas.
- onPlacesChanged(): Calls callback function of the attached container.
- clearSearchBox(): Clear textbox upon focus.
SideBar: Menu that can be toggled in and out from the main page.
- onProfileClick(): Redirect to the user profile page.
- onSettingsClick(): Redirect to the settings page.
- onLogoutClick(): Change user login state, and redirect to the login page.
LocationGetter: Component that gets browser’s current location.
- readCurrentLocation(): Get current location from the browser. On fail, try fallback methods like IP address.
- setCurrentLocation(): Save user’s current location.
PrivateRoute: Component that wraps Route, that allow redirection based on authentication.
- isAuthorized(): Check’s if the user is logged in.<br/>
Question: Has content and a pictogram representing the question.<br/>
Answer: Has content and a pictogram representing the answer.<br/><br/>

**Containers**<br/>
QuestionList
* onClickPrevQuestion(): show previous question on List
* onClickQuestion(): redirect to Detail page of question
* onClickNextQuestion(): show next question on list
* onClickIgnoreQuestion(): ignore the question
 
AnswerList
* onClickAnswer(): redirect to DetailPage of Answer
* onClickPrevAnswer(): show previous answer on List
* onClickNextAnswer(): show next answer on List
 
WriteAnswer
* getQuestionsExample(): get pre-made questions set.
* Button onClick(): if user selects one question from rendered sets sets of questions, it sets current state.picked_sample_question value to questions set’s index.
* postQuestionHandler(): check whether state.question_content is not ‘’, and if it is not ‘’ then call crQuestion(String question_content).
* onClickSubtmit: used to dispatch actionCreators.createQuestion({question_author, question_content}) to make new question.
* postBackHandler(): set current state to {...this.state, back: true}.
* postMapHandler(): set current state to {...this.state, go_map: true}.
* setLogout(): used to dispatch actionCreators.settingLogout() to log out.
* Button onClick: There are 4 buttons which call postBackHandler(), postQuestionHandler(), postMapHandler(), setLogout() functions upon which button clicked.
 
WriteQuestion
* postAnswerHandler(): check whether state.answer_content is not ‘’, and if it is not ‘’ then call crAnswer(String answer_content).
* CrAnswer(String Answer): used to dispatch actionCreators.createAnswer({answer_author, answer_content}) to make new answer.
* postBackHandler(): set current state to {...this.state, back: true}.
* setLogout(): used to dispatch actionCreators.settingLogout() to log out.
* button onClick(): There are 2 buttons one for submitting(creating) answer and the other is for logging out.
* onClickQuestionChoice(): choose a question type.
* onClickTargetLocation(): choose target location to ask.
* onClickSubmit(): used to submit question to the server.
* onClickCancel(): used to cancel writing question.
 
Detail page
* onGetQuestion(): dispatch actionCreators.getQuestion(question_id) to get matching question
* onGetAnswers(): dispatch actionCreators.getAnswers(question_id) to get matching answers.
* checkIfReceivedAnswer(Question_id): check if there is received answer and if it is call get received answer which matches with question_id.
* rateAnswers(): rate answers from answers list.
* Button onClick(): There are 3buttons two are for rate answer(up/down) and the other is used to call setLogout() to log out.
* setLogout(): used to dispatch actionCreators.settingLogout() to log out.
 
LogIn page
* onClickLogin(): used to try log in
* onClickJoin(): used to join our web.
 
Join
* onClickJoin(): used to call postJoinHandler to submit join form to server and redirects to main page.
 
Main
* onClickQuestion(): redirects to question page.
* onClickAnswer(): redirects to detail page.
* onClickNewQuestion(): redirects to question page.
* onToggleSideBar(): toggles the visibility of the SideBar component.
* getCurrentLocation(): get user’s current location from the listener.
  
Map/GoogleMap.js: Contains GoogleMapReact
- submitPlace(): set target location to be used when asking questions
- renderMarker(): render user’s choice on map for usability.
- getCurrentLocation(): get user’s current location from the LocationGetter for improved search results.

Const
* api_key.js: used to export api_key. This API is exposed as of now to ease testing on different machines. Upon deploying, should be stored internally in the server.
* Store
* store.js: Export history, middlewares. Used combineReducers to map ogaReducer to rd and router.
* actions/actionTypes.js: export actionTypes.
* actions/index.js: from actions/oga extract needed functions to other modules.
* actions/oga.js
* settingLoggedSucceed_(): it dispatches actionTypes.LOG_IN_SUCCEED and user’s information.
* settingLoggedFail_(): it dispatches actionTypes.LOG_IN_FAIL and user’s information.
* settingLogged: get user’s real password from api and compare with input password. If it does match then dispatch settingLogged and post user’s logged_in status in api to true. If it doesn’t match then dispatch settingLoggedFail_and post user’s logged_in status in api to false.
* settingLogout_: it dispatches actionTypes.LOG_OUT and user’s information.
* settingLogout: it gets user’s information and dispatches settingLogout_ and put user’s logged_in status in api to false.
* getQuestions_: it dispatches actionTypes.GET_QUESTIONS and received questions.
* getQuestions: it gets users’ questions and dispatch getQuestions_.
* getQuestion_: it dispatches actionTypes.GET_QUESTION and received question.
* getQuestion: it gets user’s question and dispatch getQuestion_.
* getAnswers_: it dispatches actionTypes.GET_ANSWERS and received answers.
* getAnswers: it gets user’s answer and dispatch getAnswer_.
* createQuestion_: it dispatches actionTypes.CREATE_QUESTION and question’s information.
* createQuestion: it posts question to server.
* createAnswer_: it dispatches actionTypes.CREATE_ANSWER and answer’s information.
* createAnswer: it posts answer to server.
* setTargetLocation_: it dispatches actionTypes.SET_TARGET_LOCATION and location’s information.
* setTargetLocation: it calls and dispatches setTargetLocation_(location target).
* reducers/oga.js: it declare initialState, manages every action according to action.type and return.
 
### Backend Design
The backend is implemented using models in the MVC design plan. Specifications of backend APIs are shown in the table below.

| Model | Api | GET | POST | PUT | DELETE |
| :---- | :------- | :--: | :--: | :--: | :--: |
| User | /login/ | X | Log in | X | X |
| | /username/ | Get user profile | X | X | X |
| | /questions/ | Get question list | X | X | X |
| | /username/location/ | Get user’s last saved location | Set user location to id location | X | X |
| Location | /location/ | Get users list near location | X | X | X |
| | /map/ | X | Selection location | X | X |
| | /map/location/ | Get location | X | X | X |
| Question | /ask/ | X | Create new question | X | X |
| | /<int:id>/detail/ | Get question details and answer list | X | X | X |
| Answer | /<int:id>/answer | X | Create new answer | Set `is_answered` flag | X |

## Implementation Plan
[[images/sprint-timeline.png]]
### Task time estimation
| Feature | Estimated time in days | Sprint | Priority | Members | Risks |
| :------ | :---: | :-: | :-: | :----- | :----- |
| Search Place from map to save coordinates | 3 | 2,3 | 1 | 엄태휘 | Displaying search recommendations |
|Question sender sends questions | 5 | 2,3 | 1 | 김민지 | |
| Question responder receives questions | 3 | 2,3 | 1 | 엄태휘 | Finding the appropriate receiver |
| Testing above features | 2 | 2,3 | 0 | 김민지, 레이첼 간, 엄태휘 | |
| Question responder answers the questions | 2 | 2,3 | 2 | 레이첼 간 | | 
| Question sender rates received answers | 1 | 2, 3 | 3 | 김민지 | |
| Testing above features | 1 | 3 | 0 | 김민지, 레이첼 간, 엄태휘 | |
| *Send auto-generated questions to users that might be interested to other users | 7 | 4 | 3 | 레이첼 간, 김민지 | Lack of past user data might hinder training |
| *Send auto-generated answers to users based on their question record | 7 | 4 | 3 | 레이첼 간, 엄태휘 | Lack of past user data might hinder training |
| Testing above features | 2 | 4 | 0 | 김민지, 레이첼 간, 엄태휘 | Testing the accuracy of the model can be hard without data |
| Users profile page | 1 | 5 | 4 | 엄태휘 | |
| Users can see questions around them on the map | 3 | 5 | 4 | 엄태휘, 김민지 | Appropriate number of markers that does not hinder visual focus |
| Testing above features | 1 | 5 | 0 | 김민지, 레이첼 간, 엄태휘 | |

_(* Machine Learning Feature)_<br/>
 
### Handling risks
* Displaying search recommendations: Use google maps API in the front end to handle this issue.
* Finding the appropriate receiver: Although the first priority in finding the question’s receiver is distance from the target location, there are many other factors like response time, reliability that has to be also considered. The best heuristic that satisfies all the conditions is still under discussion.
* Lack of past user data hinders training: Since machine learning features learn from user patterns, lack of past user history can hinder learning. Models that keeps learning as users use is under consideration.
* Appropriate number of markers that does not hinder visual focus: Show limited number of bubbles based on screen size, so that it does not hinder performance or visual focus.
 
### Testing Plan
**Unit Testing**<br/>
All components and modules should undergo unit testing. We expect code coverage to be over 90%.
- JSX: Jest & Enzyme
- Django: Python unit test

**Functional Testing**<br/>
Every API will be tested, especially those related to user locations. Since user location change will be frequent, this has to be tested rigorously. Many mock users whose location constantly changes will be created in the mock database, and tested.
- JSX: Jest & Enzyme
- Django: Python unit test

**Acceptance & Integration Testing**<br/>
* We will use cucumber to automatically test our app against various user behaviors.
* We will use Travis CI for continuous integration.
