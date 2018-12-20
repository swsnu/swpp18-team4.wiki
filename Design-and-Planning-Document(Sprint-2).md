_SoHwakAl(www.snutada.com)_

_Design and Planning Document_

# Change History

_Rev. 1.0.0 2018-10-23 - initial version_

_Rev. 1.0.1 2018-11-05_

* _implementation plan revised_

_Rev. 1.1.0 2018-11-22_

* _Django Model, API overall restructure_

_Rev. 1.1.1 2018-11-24_ 

* _Django Model, API revised_

_Rev. 1.1.2 2018-11-26_ 

* _Django Model revised_

_Rev. 1.1.3 2018-12-01_ 

*  _UI revised_

_Rev. 1.1.4 2018-12-03_ 

* _Django Model, API revised_

_Rev. 1.1.5 2018-12-03_ 

* _Testing plan revised_

_Rev. 1.1.6 2018-12-17_ 

* _Django API revised_

_Rev. 1.1.7 2018-12-18_ 

* _Django Model revised_

# System Architecture

![image](https://user-images.githubusercontent.com/42975440/50261263-2dde9480-044f-11e9-917a-70dc2f794485.png)

This is the simple overview of our project. There are three models which will be implemented in backend, as well as a number of page views which will be implemented through Angular6, in frontend. These will be communicated as a form of JSON.

# Design Details

## Models(Restructured)

This is our relational schema diagram. We will apply this for django models.

![tada_models_new](https://user-images.githubusercontent.com/29042678/50096489-34a4b600-025b-11e9-8d5a-6dc995a0abbf.PNG)

Each rectangle is schema, consists of attributes and methods for the model.

Underlined attributes are the primary key for each schema. For instance, `id` attribute in `User` schema is primary key.

Arrow means foreign key constraints. For example, `author_id` attribute in `Post` and `Comment` schema references `id` attribute in `User` schema. <!--Except for `refer_comment_id`, referred-comment and referring-comment form one-to-many relation. (There can be many referring-comment for one referred-comment)-->

There are some specific attributes and functions which need additional explanation.

### Attribute Classification and Tags 
(Applicable for User - `employee_region`, `employee_type`, `employee_how_to_pay`, `employee_pay_limit` & Post - `region`, `arbeit_type`, `pay_per_hour`)    

 We try to save the overall characteristics of the arbeit, unlike `title` and `content`. `Region`, `Type`, `How to pay`, 
and `Pay limit` attributes express overall characteristic such as 'Seoul National University station', 'Mentoring', 'Pay_hourly', 10000, etc. We are considering tagging through a total of four criteria. 

  1. Region ('설입', '낙대', '학내', ...)
  2. Type ('근장', '과외', '서비스직', ...)
  3. How to pay ('시급', '상품', '추첨', ...)
  4. Pay limit (10000)

These attributes will be used for Suggestion(in custom page) and Filtering(in bulletin page).

### User

* `user_type` attribute of `User` schema helps discriminating between employer and employee - which is enum type choosing between employer and employee. If user is employee, he/she must write `nickname` at sign up page. Else if user is employer, he/she must write `company_name` at sign up page.  

* `employee_region`, `employee_type`, `employee_how_to_pay`, `employee_pay_limit` attributes will be optionally filled in only when this user's type `employee`. Likewise, `company_name`, `company_address`, `business_content`, `representative_name`, and `employer_license_number` attributes will be optionally filled in only when this user's type is `employer`. Otherwise, these attributes will be null. 

* `employer_license_number`(a.k.a 사업자 등록 번호) will be used to filter out false business operators. 'Employer' account must authenticate either SNUmail or business license number. 

* `validate` and `activate` function will be called when validating an email & activating `User` on the sign up page. This functions will send verification email, followed by activating User. 

### Post

* `timezone` will save array consists of time. For example, [2018-11-22 16:30:00, 2018-11-22 17:00:00, 2018-11-22 18:00:00, 2018-11-22 19:00:00] means this employee wants to work at 11/22 16:30 ~ 17:00 and 18:00 ~ 19:00.

* There are `register_date` and `last_modify_date` attribute in `Post` schema. These are Datetime type, expressed like `YYYY-MM-DD HH:MM:SS`.

* `how_to_pay` will indicates that this arbeit will pay an hourly rate or give a commodity. `pay_per_hour` and `goods` attribute each show how much the work is hourly and what products can be obtained from it. Therefore, the former is expected to be null in lectures and surveys, the latter to be null for cafe or restaurant arbeit.

* `deadline` attribute means the last time of recruiting. After `deadline` or user clicks 'Close', this post will not be shown on the bulletin, but not deleted. Information on whether if this post passed deadline or user clicked 'Close' will be saved in 'is_magam_user' and 'is_magam_timeout'. This is why `isOverDeadline()` function exists, verifies whether 'is_magam_user' or 'is_magam_timeout' is true.

* `home_expect_time` attribute will give a rough estimate of how long this work will take. If this job is not at-home job, this attribute will be null.

* `is_same_person` attribute indicates whether the person who did this already should do it. Default value will be 'False', means that there is no need for only one person to do it. 

### Comment 

* `star` attribute is an evaluation of the post, five-point scale(0.5-5.0).

<!--* `refer_comment_id` refers `comment_id`, which is primary key of this comment. This is because of the existence of 'comment of comment'.(a.k.a 대댓글)-->

* There are `register_date` and `last_modify_date` attribute, similar as `Post` schema.

Additionally, we will use MySQL instead of SQLite since there have been numerous error when saving 'Datetime' type in DB and deploying on AWS EC2.

## Views

### UI(Restructured)

https://github.com/swsnu/swpp18-team4/issues/30
![image](https://user-images.githubusercontent.com/36505122/49326822-3b64d500-f59b-11e8-9e71-ea0fb991388a.png)

1. `main` (/)
- Main page of our web-service
- `Bulletin`, `Custom` buttons to navigate

2. `nav`
- This component belongs to every component
- The 'header' component
- `Main` button
- `Sign in` & `Sign up` button when user is not logged in yet
- `Alarm` & `Chatting` & `Sign out` & `My page` button when user is logged in

3. `footer`
- This component belongs to every component.
- The 'footer' component

4. `SignUpMain` (/signup)
- Sign up Main Page
- Can go to either SignUpEmployee page or SignUpEmployer page.

5. `signUpEmployee` (/signup)
- Sign up as a employee
- Get `nickname`, `email`, `authentication code`, `password`, `password confirm` as user input
- After create new account, go to `userEdit`

6. `signUpEmployer` (/signup)
- Sign up as a employer
- Get `nickname`, `email`, `authentication code`, `license number`, `password`, `password confirm` as user input
- After create new account, go to `userEdit`

5. `signIn` (/signin)
- Get `email`, `password` as user input
- If `email` and `password` are valid, go to `main`

6. `UserDetail` (/user/:id)
- Enter by clicking `My Page Button`
- Can enter whether by any other users.
- Show `user info`, `posts which user wrote`, `comments which user wrote`

7. `UserEdit` (/user/edit)
- Enter by clicking `프로필편집` as user
- Can edit `user info`

8. `Bulletin` (/post/list)
- Can filter posts list by `tag names`
- Can search posts by `title`, `contents`
- Can sort posts by `date`, `pay`, `deadline`

9. `Create` (/post/create)
- Get `title`, `region`, `Type`, `pay`, `content`, `deadline`, `timezones` as user input

10. `Detail` (/post/view/:id)
- Show details about post
- Can go to `UserDetail Page` by clicking `회사정보` button
- Can write comment about the post
- Can edit, delete, close the post if the user is author of that post

11. `Edit` (/post/edit/:id/)
- Similar to `Create` page
- Can edit post contents, but cannot edit all about comment contents

12. `Message` (/messages)
- The chatting application
- Can send message to each other

13. `Scheduler` (/scheduler)
- Make user custom timetable according to user's schedule and preference.

## Controller
![image](https://user-images.githubusercontent.com/42975440/50261026-020edf00-044e-11e9-82af-07084b553b6f.png)
This diagram shows how View and Model communicate through API. One thing to remark is that UserDetail page communicates with User, Post and Comment model since it should load all the posts and comments written by the specific user. Message view, on the other hand, does not use model on backend since it depends only on external chatting server.

### Front-end Components

Here are relations between service and component.

![pic2-1](https://user-images.githubusercontent.com/19528429/50262913-ba408580-0456-11e9-99ad-9199cd94ec8d.png)
![pic2-2](https://user-images.githubusercontent.com/19528429/50262915-bca2df80-0456-11e9-9fd1-d79132e60907.png)

#### Components
1. `SignUpComponent`:
- `buildErrMsg()`: checks if the input form is valid, and emits the error message if it is invalid.
- `onClickConfirm()`: calls signup request through django and post the new user


2. `SignInComponent`:
- `onClickSignIn()`: calls signin request through django and log-in


3. `UserDetailComponent`:
- `isMyPage()`: return true if the log-in user owns the user page or not. If so, expose 'edit' button, or expose 'send Message' button other wise. 
- `getCommentTitle()` & `findPostTitle()`: search the post title where a specific comment belongs to. It first checks my_post array, or it undergoes http calls. 
- `sendMessage()`: generate popup that can directly send message with the specific user


4. `NavComponent`: Navigation bar. There are signin/signup/logout/alarm button on the bar.
- `alarm()`: inform user some posts of which deadline is approaching - exactly less than two days left. 
- `searchClick()`: can search post with keyword.


5. `PostListComponent`:
- `getAllPosts()`: get all posts from DB when the component is first called. 
- `onClickSearch()`: search posts with keyword by title, content or title+content.
- filtering(): can filtering posts with various tags including time, region, type and pay method.
- sort(): can sort posts by register date, pay, and deadline.


6. `PostCreateComponent` & `PostEditComponent`:
- `onClickMapEvent()`: indicate the specific location of workplace
- `addToTimeZone()`: add working time segments that employer requires
- `create()`:  calls create post request through django and post the new post
- `edit()`: calls update post request through django


7. `PostViewComponent`:
- `edit()`: move to `PostEditComponent`
- `delete()`: delete post 
- `editComment()`: can edit comment
- `deleteComment()`:  can delete comment
- `sendMessage()`: generate popup that can directly send message with the specific user

#### Services

1. `logInUserService`
- `LogInUser`: Store user instance of log-in user.
- `isValidUser()`: Return boolean value that if input email and password is valid user account.

2. `userService`
- `duplicateEmail()`: This function is used when user signs up. Before sending authenticate mail through input email, checks DB to find out if there is duplicate email.
- `createEmployee()`: Create Employee account.
- `createEmployer()`: Create Employer account.
- `updateEmployee()`: Update Employee account.
- `updateEmployer()`: Update Employer account.
- `getUserById()`: Get User account by id. User can be either Employer or Employee.

3. `commentService`
- `getCommentsbyUserId()`: Get list of comments relevant to employer id.
- `computeAverageStar()`: Compute average star by looking up comments list and return it as double. 
- `createComment()`: Create comment.
- `updateComment()`: Update comment.
- `deleteComment()`: Delete comment.

4. `arbeitService`
- `getArbeitPosts()`: Get all arbeit posts from DB.
- `getArbeitPostById()`: Get a single arbeit post by id.
- `filterArbeitPost()`: After calling getArbeitPosts(), filter the posts by arguments such as region, arbeit type and time zone. 
- `createArbeitPost()`: Create arbeit post.
- `updateArbeitPost()`: Update arbeit post.
- `deleteArbeitPost()`: Delete arbeit post.

`researchService` and `lectureService` have similar structure to `arbeitService`.

5. `surveyService`
- `ifAlreadyResponded()`: Figure out whether specific user already responded to a selected survey by looking up survey_response table.
- `getSurveys()`: Get all surveys when user entered to Survey Bulletin.
- `getSurveyById()`: Get a single survey by survey id.
- `getQuestionsBySurveyId()`: Get a list of questions that corresponds to survey id.
- `getResponsesBySurveyId()`: Get a list of responses that corresponds to survey id.
- `getRespondedSurveysByUserId()`: Get a list of survey that certain user responded. When the user enters to survey bulletin, user can easily notice which survey is already done or not. 
- `createSurvey()`: Create survey.
- `createQuestions()`: Create survey questions.
- `createResponse()`: Create survey response.
- `deleteSurvey()`: Delete Survey. When this function is called, it should delete all following survey questions and responses. 

## API(Restructured)

Our REST API structure is like this:

![tada_api_new](https://user-images.githubusercontent.com/29042678/50094271-2a33ed80-0256-11e9-888a-57ceff7cab5b.PNG)

# Implementation Plan

Since User Stories are deeply connected with front-end components, we classified tasks for this project by component or function. The corresponding service and back-end deployment were also included.
In 'Difficulty', one white star means half of black star. The more stars there are, the more difficult they are to implement.
'Dependency' specifies components that must be created after this component is created.

**This is our implementation plan in sprint 3:**

![sprint3](https://user-images.githubusercontent.com/29042678/47340692-029f2980-d6da-11e8-9e28-04c8fb61776a.PNG)

First of all, our team will discuss the CSS(Bootstrap) we will use in this project with the main page.
We must complete 'Title' and 'SignIn' before other components.

**Our plan is modified since we haven't done all tasks assigned at sprint 3.**

**This is our implementation plan in sprint 4:**

![sprint4](https://user-images.githubusercontent.com/29042678/47987123-1313c300-e122-11e8-9074-0119b3147319.PNG)

'Research' and 'Lecture' are expected to take less time since it has similar structure as 'Arbeit'.

**In sprint 5 & 6,** we plan to implement 'EmployerPage', 'Sorting & Filtering Posts', 'SurveyBulletin', 'SurveyCreate', 'SurveyDetail', 'SurveyResult' components, also 'Recommending System(Optional)' and 'Alarm System(Optional)'. In the case of 'Sorting & Filtering posts', it is expected to be challenge.
A specific implementation plan will be made after the sprint has progressed to some extent.

All implementation plans can be changed after actual implementation.

# Testing Plan

### Unit Testing

Every components(including routing components), services, modules should be tested. We will test Angular6 using Jasmine & Karma, and will test Django using Python unit test. We set a goal of 90 percent code coverage.

### Funtional Testing

Every APIs should be tested. Same as unit testing, we will test Angular6 using Jasmine & Karma(via httpClient, Spy, etc.),
and will test Django using Python unit test. 
We should test all services and especially be careful about security against invaild access(by unauthorized user).

Based on revised implementation plan, we tested User in sprint 5, and will test Post, Comment in sprint 6.

### Acceptance & integration testing

Acceptance testing: Mocha excellently supports for executing asynchronous test scenarios, and it is used for acceptance testing. Therefore We will exploit Mocha for testing user stories written in sprint 1. 

Integration testing: As we already learned in practical class, we will use travis CI for integration test.