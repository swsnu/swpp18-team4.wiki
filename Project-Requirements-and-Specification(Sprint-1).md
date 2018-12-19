_SoHwakAl(www.snutada.com)_

_Requirements and Specification Document_

# Change History

_Rev. 1.0 2018-10-08 - initial version_

_Rev. 1.0.1 2018-10-16 - second version_
* _Add User Story Exceptions_
* _Add User Stories 15~16_
* _Add User Interface Requirements_
* _Add Implementation Plan(When we will implement each function applicable to User Story)_

_Rev. 1.0.2 2018-10-22 - third version_
* _Update Implementation Plan_
* _Add User Stories 0_

_Rev. 1.1.0 2018-11-26 - First Restructure version_ 
* _Restructure User Interface Requirements_

_Rev. 1.1.1 2018-12-03 - Second Restructure version_ 
* _Restructure User Story_

_Rev. 1.1.2 2018-12-13 - Third Restructure version_ 
* _Modify some User Story_

_Rev. 1.1.3 2018-12-13 - Fourth Restructure version_ 
* _Modify User Story_

# Project Abstract

 A part-time job is one of essentials for college students, but it is getting difficult to grab a chance of arbeit. College students usually have highly variable schedules due to team projects or club activities, but owners tend to prefer long-term part-timers rather than short. There exists plenty of arbeit-matching websites but they are not suitable for short-term seekers, and those are usually matched by acquaintance or through personal SNS. However in those ways, those posts cannot reach to people who are really willing to apply. To solve this problem, we will build an integrated platform that allows people both to find and advertise jobs, such as short-term part-time job, surveys, pinch-hitter, etc. For example, if a cafe owner at Seoul National University station seeks short-term part-time job posts, a job seeker who prefer to get arbeit near school recognizes it. In addition, using our reputation system, it is able to make sure it's a good place to work. Not only short-term arbeit, we also provide other ways to gain money or gift using spare time. There are bulletin boards with information of survey and lecture that hand out gifts to participants.

 For now, we will provide service within and around Seoul National University's campus and its surroundings(Seoul National University station, Nakseongdae, and Nokdu).


# Customer

**In General**, a man/woman who wants to make money by making spare time will use this site. 

**Specifically**, we expect employer/employee who wants to find pinch-hitter of employee urgently, researcher looking for participants in the experiment/survey, and Seoul National University student who wants to make money when he/she has time, by participating in research or doing a short-term part time job to use it.

# Competitive Landscape

There are several major arbeit websites such as ‘Alba Heaven’ or ‘Albamon’, ‘JobKorea’. Those are integrated arbeit platform which provide various service.

**Alba Heaven** offers various sorting criteria such as location, arbeit type, and time. They also manage short-term-arbeit-only-bulletin. There are about 70 posts on Gwanak-gu out of 5000 on the bulletin. A System has been established to post resumes and apply them online. However, it is difficult to compare posts with each other because Alba Heaven do not distinguish pay criteria. In order to sort posts by pay, users should calculate the pay which is stated as hourly, daily or weekly. Also review section is separated from bulletin board, so user cannot navigate them easily.

**Snulife**, SNU community that only SNU members can access, provides similar services. There are two bulletins – tutoring and general jobs. Only arbeits of which workplace is near SNU are posted, so people do not need to filter location when they look for jobs. However, those bulletins only offer keyword search, so it’s user's work to figure out suitable search keyword in order to get jobs. 

**Job cracker**, a short-term arbeit website, has neat functionality and UI. But Job cracker covers too wide region, so users have difficulty in finding a arbeit on specific area. Job cracker also lacks search criteria and do not have sorting criteria. Compared to job cracker, TaDa focuses on limited target area. TaDa offers various and practical search and sorting criteria , of course.

TaDa covers not only arbeit but also survey service. **Money survey**, a famous Korean survey website, share motto with TaDa - earn money through responding surveys. Money survey users can gain a point by answering the survey. However, the registering fee is too high(over $100). UI is too messy to post or answer the survey. TaDa users can make and respond surveys for free, and TaDa provides neat UI which can lessen users' repulsion for the website. 

# User Stories(Restructured)

### Case 1. Access TaDa main page
- Feature: Access TaDa site
- Scenario: I want to access TaDa main page for appreciating TaDa's sophisticated UI!
- Acceptance test:
   - Given: I opened my web browser with my PC connected on Internet.
   - When: I type 'www.snutada.com' and press Enter key.
   - Then: I move to TaDa main page and see navigation bar & 2 BIG buttons: bulletin & scheduler.
- Exception: Our TaDa server was down due to uncontrollable error.

### Case 2. Registering on TaDa as employer
- Feature: Register membership on TaDa as employer
- Scenario: I want to post notice on TaDa and TaDa requires me to register membership first for thorough identification.
- Acceptance Test:
   - Given: I am on the 'Sign up page'.
   - When: I click 'Employer', fill the required form including email, password, password confirmation, company name, check email & nickname duplication and click 'done' button.
   - Then: I get the membership of TaDa and have permission to post on bulletin board.
- Exception 1: User does not fill all essential blanks and click finish button.
- Exception 2: User does not execute email duplicate validation.

### Case 3. Registering employer information 
- Feature: register one's preferred arbeit type or research/survey topic 
- Scenario: I want to get alarm on physics tutoring notice. 
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred arbeit type 'tutoring' and click the 'register' button.
   - Then: I can hear alarm whenever tutoring arbeit announcement is posted on bulletin.

### Case 4. Registering on TaDa as employee
- Feature: Register membership on TaDa as employee
- Scenario: I want to register membership on TaDa to fully enjoy its service.
- Acceptance Test:
   - Given: I am on the 'Sign up page'.
   - When: I click 'Employer', fill the required form including email, password, password confirmation, nickname, check email & nickname duplication and click 'done' button, then TaDa sends email authentication through snu-mail that I entered.
   - Then: If I click 'Sign-up' button on snu-mail, I finally get the membership of TaDa and can access my page.
- Exception 1: User does not fill all essential blanks and click finish button. 
- Exception 2: User does not execute email & nickname duplicate validation.
- Exception 3: User does not get email authentication mail since SNU mail server is down.

### Case 5. Check my page

### Case 5. Registering employee information
- Feature: register one's preferred time zone.
- Scenario: I have long vacancy on Tuesday & Thursday 11AM - 5PM. I want alarm whenever there comes job at that time.
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred time zone and click the 'register' button.
   - Then: I can hear alarm whenever arbeit announcement on that time is posted on bulletin.
- Exception: User chooses invalid preferred time zone, such as end time precedes start time.

### Case 6. Finding arbeit that you want
- Feature: Search arbeit
- Scenario: I want to find arbeit near SNU.
- Acceptance test:
   - Given: I'm on the TaDa main page.
   - When: I click 'bulletin' button on main page.
   - Then: I move to bulletin board and see latest posts.
- Exception: User tries to see bulletin board without sign-in. Then user will be automatically redirected to sign-in page. This sign-in or come-back policy is applied to all pages below.

### Case 7. Sorting posts
- Feature: sort posts according to some criteria chosen by user.
- Scenario: I want to respond to the survey in the order that the expected value of compensation is large. 
- Acceptance Test:
   - Given: I am on the bulletin board.
   - When: I choose one sorting criterion. 
   - Then: I get a list of posts sorted by the chosen criterion.
- Exception: User does not choose sorting criterion.

### Case 8. Filtering posts
- Feature: filter posts by some labels chosen by user.
- Scenario: I want to get job which workplace is located only inside campus, not outside. 
- Acceptance Test:
   - Given: I am on the bulletin board.
   - When: I choose one filtering label. 
   - Then: I get a list of posts filtered by the chosen label.
- Exception: User does not choose label.

### Case 9. Posting on bulletin board
- Feature: Post on bulletin board
- Scenario: I have to find out pinch-hitter for my arbeit because of my family trip.
- Acceptance test:
   - Given: I'm on the bulletin board
   - When: I click the 'write' button.
   - Then: I write post on the bulletin board.
- Acceptance test:
   - Given: On 'write post' page, I filled out all forms that TaDa requires such as time, place and arbeit type.
   - When: I click the 'create post' button.
   - Then: New post is created on the bulletin board.
- Exception: User does not fill all essential blanks to create post.

### Case 11. See arbeit detail
- Feature: review and rate stars on enterprise or research institute after arbeit.
- Scenario: I did part-time work through TaDa, but the enterprise paid me less than original notice. I want to let people who would like to work here know this. 
- Acceptance Test:
   - Given: I am on the review section on 'enterprise page'.
   - When: I rate starts on the enterprise and write review my experience, and click 'register' button.
   - Then: I see my review on the page and star is updated. 
- Exception: User rates stars on review page without any single word of comment.

### Case 12. Rating & Write Comment on the Post 
- Feature: review and rate stars on enterprise or research institute after arbeit.
- Scenario: I did part-time work through TaDa, but the enterprise paid me less than original notice. I want to let people who would like to work here know this. 
- Acceptance Test:
   - Given: I am on the review section on 'enterprise page'.
   - When: I rate starts on the enterprise and write review my experience, and click 'register' button.
   - Then: I see my review on the page and star is updated. 
- Exception: User rates stars on review page without any single word of comment.

### Case 13. Delete Post 
- Feature: getting alarm of arbeits approaching deadine 
- Scenario: I want to get alarm for new arbeit, survey, lecture. 
- Acceptance Test:
   - Given: I am on TaDa site.
   - When: I logged in TaDa, and new arbeit, survey, or lecture is registered.
   - Then: I get alarms for new arbiet, survey, lecture.
- Exception: User didn't log in TaDa.
- Exception: None of the arbeit, survey, or lecture is registered on TaDa recently.

### Case 14: Chatting

### Case 15. Using Scheduler
- Feature: recommend arbeit automatically by employee's preference & time zone. 
- Scenario: I want to get recommendation based on my preference & time zone, by site's automatic algorithm.
- Acceptance Test:
   - Given: I am on TaDa main site, and registered my preference & time zone.
   - When: I logged in TaDa. 
   - Then: I get a list of recommended arbeit.
- Exception: User didn't register preference & time zone for arbeit completely.
- Exception: TaDa's recommendation algorithm can't find any arbeit based on user's preference & time zone.



---------------------------------------------------------------------------------------------------------------

### Case 4. Searching lab arbeit that you want
- Feature: Search SNU lab arbeit.
- Scenario: I want to participate one of SNU research as a subject.
- Acceptance test:
   - Given: I'm on the bulletin page.
   - When: I see the filter zone in the page.
   - Then: I filter posts by 'lab arbeit' and see latest 'lab arbeit' posts.
- Exception: there is no 'lab arbeit' posts yet.

### Case 5. Participating in survey and gain rewards.
- Feature: Search survey.
- Scenario: I want to participate in survey in order to gain rewards.
- Acceptance test:
   - Given: I'm on the 'bulletin page'
   - When: I see the filter zone in the page.
   - Then: I filter posts by 'survey' and see latest 'survey' posts.
- Exception: there is no 'survey' posts yet. Or there is no reward for participating in survey.

### Case 6. Posting on survey post
- Feature: post survey link on bulletin board
- Scenario: I have to convey a survey as a 'Writing basic' class assignment.
- Acceptance test:
   - Given: I'm on the bulletin board.
   - When: I click the 'write' button and set the 'Type' to 'survey'.
   - Then: I link the survey form and post it on the bulletin board.
- Exception: User does not fill all essential blanks to create post.

### Case 7. Participating lectures
- Feature: Search lectures.
- Scenario: I want to participate lecture and get some gifts.
- Acceptance test:
   - Given: I'm on the 'bulletin board.
   - When: I see the filter zone in the page.
   - Then: I filter posts by 'lecture' and see latest 'leture' posts.

### Case 10. Registering your preferred time zone (Sprint 3)
- Feature: register one's preferred time zone.
- Scenario: I have long vacancy on Tuesday & Thursday 11AM - 5PM. I want alarm whenever there comes job at that time.
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred time zone and click the 'register' button.
   - Then: I can hear alarm whenever arbeit announcement on that time is posted on bulletin.
- Exception: User chooses invalid preferred time zone, such as end time precedes start time.

### Case 11. Registering your preference for arbeit, research, and survey (Sprint 3)
- Feature: register one's preferred arbeit type or research/survey topic 
- Scenario: I want to get alarm on physics tutoring notice. 
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred arbeit type 'tutoring' and click the 'register' button.
   - Then: I can hear alarm whenever tutoring arbeit announcement is posted on bulletin.

### Case 15. Recommending arbeit (Sprint 5)
- Feature: recommend arbeit automatically by employee's preference & time zone. 
- Scenario: I want to get recommendation based on my preference & time zone, by site's automatic algorithm.
- Acceptance Test:
   - Given: I am on TaDa main site, and registered my preference & time zone.
   - When: I logged in TaDa. 
   - Then: I get a list of recommended arbeit.
- Exception: User didn't register preference & time zone for arbeit completely.
- Exception: TaDa's recommendation algorithm can't find any arbeit based on user's preference & time zone.

### Case 16. Getting alarm (Sprint 5)
- Feature: getting alarm for new arbeit, survey, lecture.
- Scenario: I want to get alarm for new arbeit, survey, lecture. 
- Acceptance Test:
   - Given: I am on TaDa site.
   - When: I logged in TaDa, and new arbeit, survey, or lecture is registered.
   - Then: I get alarms for new arbiet, survey, lecture.
- Exception: User didn't log in TaDa.
- Exception: None of the arbeit, survey, or lecture is registered on TaDa recently.

### Future Case... Coming soon! 

- Getting alarm based on my information
- Getting TaDa Magazine 
- Getting Ceritification

# User Interface Requirements
![first_ui](https://user-images.githubusercontent.com/36505122/46468646-f1b27500-c80b-11e8-9a20-24edde66a5a2.jpg)

![ui](https://user-images.githubusercontent.com/36505122/47013600-b6f0fb00-d182-11e8-8218-0fdee1768452.jpg)
Both Lecture and SNU Lab arbeit share common 'writing form' & 'detail form' with arbeit.

--------------------------------------------------------------------------------------------------------------------------
# New User Interface Requirements

## Main page
![tada main](https://user-images.githubusercontent.com/29042678/48998368-a4f97380-f196-11e8-9303-fca4f2e4c991.jpg)

## My page
![tada mypage](https://user-images.githubusercontent.com/29042678/48998384-aa56be00-f196-11e8-884f-dc8ef6a717ec.jpg)

## Message page
![tada message](https://user-images.githubusercontent.com/29042678/48998373-a6c33700-f196-11e8-9f19-5781dc75eee2.jpg)

## Bulletin page
![tada bulletin](https://user-images.githubusercontent.com/29042678/48998355-9a3ede80-f196-11e8-8a63-7c6329d6bfd6.jpg)

## Create & Edit page
![tada create edit](https://user-images.githubusercontent.com/29042678/48998357-9c08a200-f196-11e8-954b-534c672ce03e.jpg)

## Custom page
![tada custom](https://user-images.githubusercontent.com/29042678/48998361-9e6afc00-f196-11e8-81e8-248220f0b150.jpg)

## Detail page
![tada detail](https://user-images.githubusercontent.com/29042678/48998365-a034bf80-f196-11e8-8d29-07fe891c671c.jpg)

