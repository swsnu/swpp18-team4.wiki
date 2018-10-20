_SoHwakAl(www.snutada.com)_

_Design and Planning Document_

_Rev. 1.0 2018-10-11 - initial version_

# System Architecture
![image](https://user-images.githubusercontent.com/42975440/47261223-645a6a80-d505-11e8-9b1c-e47faa9f9967.png)

# Design Details

## Models
This is our relational schema diagram. We will apply this for back-end django models.

![models](https://user-images.githubusercontent.com/29042678/47260292-c27e5200-d4f3-11e8-97cd-a07fbba68e35.JPG)

Each rectangle is schema, consists of attributes and methods for the model.

Underlined attributes are the primary key for each schema. For instance, `id` attribute in `User` schema is primary key, and `id` & `user_id` attribute make up primary key for `Survey_response` schema.

Arrow means foreign key constraints. For example, `id` attribute in 'Survey_question' schema references `survey_id` attribute in `Post_survey` schema.

There are some specific attributes and tables which need additional explanation.
* `employer_id` attribute of `Star&Comments` schema references `id` of `User` schema, who is registered for employer. Likewise, `employee_id` attribute of `Star&Comments` schema references `id` of `User` schema, who is registered for employee. `type` attribute of `User` schema helps discriminating between employer and employee - which is enum type consists of employer and employee. 
* There are `register_date` and `last_modify_date` attribute in several tables. These are timestamp type, expressed like `YYYY-MM-DD HH:MM:SS`. This applies in `response-date` attribute of `Survey_response` schema commonly. `start_time` attribute in `Post_lecture` schema is date type, similar as timestamp type except for input method(user should input specific time).
* `question_type` attribute of `Survey_question` is enum type, consists of objective-one(only choose one choice), objective-multiple(choose more than two choices), subjective-number(expected answer is number), subjective-string(expected answer is string). We can determine expected answer type by this attribute. 
* `is_essential` attribute of `Survey_question` is bool type, must answer(not null) when it's true.
* `last_modify_date` isn't an attribute of `Post_survey` schema, cause we will not support edit for survey posts - however, this can be changed in subsequent sprint.  
* There are sufficient discussion of dividing `User` schema into `User`, `Employee_preference`, `Employer_introduction` and separating `Star&Comments` from posts(subordinate to `Employer`, not each posts).
* Since we are still arguing about the data type of `timezone` attribute of `Employee_preference`, `Post_arbeit`, `Post_research`, `choice` attribute of `Survey_question`, and `response` attribute of `Survey-response`, this parts can be changed in subsequent sprints.  

## Views
### UI
https://github.com/swsnu/swpp18-team4/blob/master/View.pdf

0. `titleComponent`
- subcomponent to all pages
- show `Sign Up button`, `Sign In button` when 로그인 안했을 때
- show `Sign Out button`, `My Page button` when 로그인 했을 때

1. `main` (/)
- Main page of our web-service
- `Arbeit`, `Research Arbeit`, `Survey`, `Lecture` buttons to go to each bulletin

2. `signUpMain` (/sign_up)
- go to `(/sign_up/employee)` or `(/sign_up/employer)`

3. `signUpEmployee (/sign_up/employee)
- sign up as a employee
- get `name`, `email`, `authentication code`, `password`, `password confirm` as user input

4. `signUpEmployer (/sign_up/employer)
- sign up as a employer
- get `name`, `email`, `password`, `password confirm`, `company name`, `company address`, `representative name`, `representative phone number` as user input

5. `signIn` (/sign_in)
- get `email`, `password` as user input
- if `email`, `password` are valid, go to `main`

6. `myPageEmployee` (/employee_mypage)
- enter by clicking `My Page Button` as employee
- can edit `password`, `new password confirm`, `new password confirm`, `prefer region`, `prefer timeZone`, `prefer arbeitType`

7. `myPageEmployer` (/employer_mypage)
- enter by clicking `My Page Button` as employer
- can edit `password`, `new password confirm`, `new password confirm`

8. `arbeitBulletin` (/arbeit)
- can filter or sort arbeit posts list

9. `arbeitPostCreate` (/arbeit/create)
- get `title`, `region`, `arbeitType`, `pay`, `content`, `managerName`, `managerPhoneNumber`, `timeZone` as user input

10. `arbeitPostDetail` (/arbeit/:id)
- show details about arbeit
- by clicking `goToEmployerPage button`, can go to `employerPage`

11. `arbeitPostEdit` (/arbeit/:id/edit)
- similar to `arbeitPostCreate Page`

12. `employerPage` (/employer/:id)
- show employer's information
- can leave a comment to the employer
- show comments that the employer has received.
- show average star points

13. `surveyBulletin` (/survey)
- show `surveyList`

14. `surveyCreate` (/survey/create)
- get `question title`, `question choice` as user input
- `questionType` is objective question or subjective question
- click `+` to add question or choice option, click `-` to delete

15. `surveyDetail` (/survey/:id)
- show details about survey
- author can `delete` the survey or `viewResult` of the survey

16. `surveyResult` (/survey/:id/result)
- click `listTab` to view results as lists
- click `graphTab` to view results as graphs
### Frontend Components
(상수 그림)

#### Components

1. `mainComponent` (/)
-  `onClickArbeitBulletin()`: go to arbeit bulletin.
-  `onClickResearchBulletin()`: go to research bulletin.
-  `onClickSurveyBulletin()`: go to survey bulletin.
-  `onClickLectureBulletin()`: go to lecture bulletin.

2. `titleComponent` (/ all below)
- `ngOnInit()`: check the log-in state of user and decide what buttons should be exposed. If user is not log-in, user must see Signin button, Sign-up button. If user is log-in, user must see SignOut button and MyPage button. 
- `onClickSignIn()`: go to sign in page.
- `onClickSignUp()`: go to sign up page.
- `onClickSignOut()`: user logs out .
- `onClickMyPage()`: go to my page.
- `onClickTitleImage()`: go to main page if user clicks title image.

3. `signInComponent` (/sign_in)
- `onclickSignIn()`: decide whether current log-in attempt is valid with input email and password. If it succeeds user returns to main page in log-in state, or pops up alert window. 

4. `signUpMainComponent` (/sign_up)
- `onClickEmployerSignUp()`: go to /sign_up/employer page.
- `onClickEmployeeSignUp()`: go to /sign_up/employee page.

5. `signUpEmployeeComponent` (/sign_up/employee)
- `authenticate()`: when user clicks 'authenticate' button after entering email, checks if input email is duplicated and then sends authenticate code toward the email address. 
- `confirm()`: check if all signup form is filled and valid. When the entry is successfully inserted user goes to my page. If it fails, pops alert window. 

6. `signUpEmployerComponent` (/sign_up/employer)
- `confirm()`: check if all signup form is filled and valid. When the entry is successfully inserted without email duplicate, user goes to my page. If it fails, pops alert window. Unlike signUpEmployeeComponent, employer's email may not be snumail, so TaDa does not send authentication code.

7. `myPageEmployeeComponent` (/employee_mypage)
- `ngOnInit()`: get user information by log-in user id.
- `confirm()`: store all updated information on my page.

8. `myPageEmployerComponent` (/employer_mypage)
- `ngOnInit()`: get user information by log-in user id.
- `confirm()`: store all updated information on my page.

9. `employerPageComponent` (/employer/:id)
- `ngOnInit()`: get user information by log-in user id.
- `getComments()`: get comments and stars by employer id.

10. `arbeitBulletinComponent` (/arbeit)
- `createArbeitPost()`: go to create arbeit post page.
- `sortArbietPost()`: sort arbeitPostList by argument criterion.
- `displayArbeitPostArray()`: get array of arbeit posts that will be exposed to user by filtering some input arguments and then sort. 

11. `arbeitPostDetailComponent` (/arbeit/:id)
- `onClickEmployerMyPage()`: go to employer page to examine the reputation of the employer.  
- `onClickArbeitBulletin()`: go to arbeit bulletin.
- `editArbeitPost()`: update arbeit post.
- `deleteArbeitPost()`: delete arbeit post.

12. `arbeitPostEditComponent` (/arbeit/:edit)
- `confirm()`: update edited version of arbeit post.
- `goBack()`: go back to arbeit detail page.

13. `arbeitPostCreateComponent` (/arbeit/create)
- `confirm()`: create arbeit post.
- `goBack()`: go back to arbeit bulletin.

Research and Lecture components are similar with Arbeit. 

14. `surveyBulletinComponent`
- `createSurveyPost()`: go to create survey post page.
- `displaySurveyPostArray()`: get array of survey posts that will be exposed to user.

15. `surveyDetailComponent` (/survey/:id)
- `getSurveyById()`: get a single survey by survey id.
- `getQuestions()`: get questions from survey_question table.
- `confirm()`: store html components in Response class, and post them it on survey_response table.
- 'onClickSurveyResult()': Go to result page.

16. `surveyCreateComponent` (/survey/create)
- `onClickQuestionAdd()`: append a single entry in question array.
- `onClickQuestionDelete()`: delete an entry in question array.
- `onClickChoiceAdd()`: append a single entry in choice array. Choice array is only created when user puts objective type question. 
- `onClickChoiceDelete()`: delete an entry in choice array.
- `confirm()`: processes all lines of questions on html and put it in to Question class. Post it on post_survey table and survey_question table. 

17. `surveyResultComponent` (/survey/:id/result)
- `getSurveyById()`: get a single survey by survey id.
- `getQuestions()`: get questions from survey_question table.
- `getResponses()`: get responses from survey_reponse table. 
- `showGraph()`: interprete survey responses and show them to various graph types.

#### Services

1. `LogInUserService`
- `LogInUser`: store user instance of log-in user.
- `isValidUser()`: return boolean that if input email and password is valid user account.

2. `UserService`
- `duplicateEmail()`: this function is used when user signs up. Before sending authenticate mail through input email, checks DB to find out if there is duplicate email.
- `createEmployee()`: create Employee account.
- `createEmployer()`: create Employer account.
- `updateEmployee()`: update Employee account.
- `updateEmployer()`: update Employer account.
- `getUserById()`: get User account by id. User can be either Employer or Employee.

3. `commentService`
- `getCommentsbyUserId()`: get list of comments by employer id.
- `computeAverageStar()`: compute average star by looking up comments list and return it as double. 
- `createComment()`: create comment.
- `updateComment()`: update comment.
- `deleteComment()`: delete comment.

4. `ArbeitService`
- `getArbeitPosts()`: get all arbeit posts from DB.
- `getArbeitPostById()`: get a single arbeit post by id.
- `filterArbeitPost()`: After calling getArbeitPosts(), filter the posts by arguments such as region, arbeit type and time zone. 
- `createArbeitPost()`: create arbeit post.
- `updateArbeitPost()`: update arbeit post.
- `deleteArbeitPost()`: delete arbeit post.

ResearchService and LectureService have similar structure with ArbeitService

5. `SurveyService`
- `ifAlreadyResponded()`: figure out whether specific user already responded to a selected survey by looking up survey_response table
- `getSurveys()`: get all surveys when entering to Survey Bulletin
- `getSurveyById():` get a single survey by survey Id
- `getQuestionsBySurveyId()`: get a list of questions that corresponds to input survey Id
- `getResponsesBySurveyId()`: get a list of reponses that corresponds to input suvey id
- `getRespondedSurveysByUserId()`: get a list of survey lists that certain user reponded. When the user enters to survey bulletin, user can easily notice which survey is already done or not. 
- `createSurvey()`: create survey
- `createQuestions()`: create survey questions 
- `createResponse()`: create survey response
- `deleteSurvey()`: delete Survey. when this function is called, it should all delete following survey questions and responses. 

## API
![api](https://user-images.githubusercontent.com/29042678/47261265-2742a800-d506-11e8-9904-2ee44ce83986.PNG)

# Implementation Plan

# Testing Plan