_SoHwakAl(www.tada.com)_

_Requirements and Specification Document_

_Rev. 1.0 2018-10-04 - initial version_

# Project Abstract

   A part-time job is one of essentials for college students, but it is getting difficult to grab a chance of arbeit. College students usually have highly variable schedules due to team projects or club activities, but owners tend to prefer long-term part-timers rather than short. There exists plenty of arbeit-matching websites but they are not suitable for short-term seekers, and those are usually matched by acquaintance or through personal SNS. However in those ways, those posts cannot reach to people who are really willing to apply. To solve this problem, we will build an integrated platform that allows people both to find and advertise jobs, such as short-term part-time job, surveys, pinch-hitter, etc. For example, if a cafe owner at Seoul National University station seeks short-term part-time job posts, a job seeker who prefert to get arbeit near school recognizes it. In addition, using our reputation system, it is able to make sure it's a good place to work. Not only short-term arbeit, we also provides other ways to gain money or gift using spare time. There are bulletin boards with information of survey and lecture that hand out gifts to participants.
   For now, we will provide service within and around Seoul National University's campus and its surroundings(Seoul National University station, Nakseongdae, and Nokdu).
For now, we will provide service within and around Seoul National University's campus and its surroundings(Seoul National University station, Nakseongdae, and Nokdu).

# Customer

**In General**, a man/woman who wants to make money by making spare time will use this site. 

**Specifically**, we expect employer/employee who wants to find out pinch-hitter of employee urgently, researcher looking for participants in the experiment/survey, and Seoul National University student who wants to make money when he/she has time, by participating in research or doing a short part time job to use it.

# Competitive Landscape

There are several major arbeit websites such as ‘Alba Heaven’ or ‘Albamon’, ‘JobKorea’. Those are integrated arbeit platform which provide various service.

**Alba Heaven** offers various sorting criteria such as location, arbeit type, time. They also manage short-term arbeit-only-bulletin. There are about 70 posts on Gwanak-gu out of 5000 on the bulletin.  A System has been established to post resumes and apply them online. However, it is difficult to compare posts with each other because Alba Heaven do not distinguish pay criteria. In order to sort posts by pay, users should calculate the pay which is stated as hourly, daily or weekly. Also review section is separated from bulletin board, so user cannot navigate them easily.

**Snulife**, SNU community that only SNU members can access provide similar services. There are two bulletins – tutoring and general jobs. Only arbeits of which workplace is near SNU are posted, so people do not need to filter location when they look for jobs. However those bulletins only offer keyword search, so it’s user work to figure out suitable search keyword in order to get jobs. 

**Job cracker**, a short-term arbeit website, have neat functionality and UI. But, job cracker cover too wide area, so users have difficulty in finding a arbeit on specific area. Job cracker also has ambiguous, few search criteria, and do not have sorting criteria. Compare to job cracker, TaDa raise concentration and distinction by limiting target area. In addition, TaDa has various, definite search criteria and also has sorting criteria, of course.

TaDa covers not only arbeit but also survey service.

**money survey**, a famous Korean survey website, have same motto with TaDa: "Earning Money". Money survey users can get a point by answering the survey, however, the registering fee is too high(over $100) and UI is too messy to post or answer the survey. Compare to money survey, TaDa users can post and answer the survey for free, and TaDa provide neat UI that lessen users' repulsion for the website. 

# User Stories

- 회원가입(고용주/고용인)
- 단기 알바 고용주 구하기

### 원하는 알바 찾기
- Feature: Search arbeit
- Scenario: I want to find arbeit near SNU.
- Acceptance test:
   - Given: I'm on the main page.
   - When: I click 'arbeit' button on main page.
   - Then: I move to 'arbeit' bulletin board and see latest posts.

### 알바 게시판 글 올리기
- Feature: Post on 'arbeit' bulletin board
- Scenario: I have to find out pinch-hitter for my arbeit because of my family trip.
- Acceptance test: 
   - Given: I'm on the 'arbeit' bulletin board
   - When: I click the 'writing' button.
   - Then: I write post on the bulletin board.

### 실험 알바 구하기
- Feature: Search SNU lab arbeit.
- Scenario: I want participate one of SNU research as a subject.
- Acceptance test: 
   - Given: I'm on the main page.
   - When: I click the 'research' button on main page.
   - Then: I move to 'research' bulletin board and see latest posts.

### 설문조사 참여하기
- Feature: Search survey.
- Scenario: I want to participate in survey in order to gain rewards.
- Acceptance test: 
   - Given: I'm on the 'main page'
   - When: I click the 'survey' button on main page.
   - Then: I move to 'survey' bulletin board and see latest posts.

### 설문조사 글쓰기
- Feature: Make survey form and post it on 'survey' bulletin board
- Scenario: I have to do a survey as a 'writing basic' class assignment.
- Acceptance test:
   - Given: I'm on the 'survey' bulletin board.
   - When: I click the 'writing' button.
   - Then: I make my survey form and post it on the 'survey' bulletin board.

### 설문조사 결과 확인하기
- Feature: Check result of my survey.
- Scenario: I want to check my survey result.
- Acceptance test: 
   - Given: I'm on the 'survey page'.
   - When: I click my article and click 'check'.
   - Then: A window that shows result pops.

### 강연 참여하기
- Feature: Search lectures.
- Scenario: I want to participate lecture and get some gifts.
- Acceptance test: 
   - Given: I'm on the 'main page'
   - When: I click the 'lecture' button.
   - Then: I move to 'research' bulletin board and see latest lectures.

### 고용주 회원가입
- Feature: Register membership on TaDa as employer 
- Scenario: I want to post notice on TaDa and TaDa requires me to register membership first for thorough identification.
- Acceptance Test:
   - Given: I am on the 'membership page'.
   - When: I fill the form including business license number and click 'done' button.
   - Then: I get the membership of TaDa and have permission to post on bulletin board.

### 고용인 회원가입
- Feature: Register membership on TaDa as employee
- Scenario: I want to register membership on TaDa to fully enjoy its service. 
- Acceptance Test:
   - Given: I am on the 'membership page'.
   - When: I fill the form and click 'done' button.
   - Then: I get the membership of TaDa and can access my page.

### 선호하는 시간대 등록
- Feature: register one's preferred time zone.
- Scenario: I have long vacancy on Tuesday & Thursday 11AM - 5PM. I want alarm whenever there comes job at that time.
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred time zone and click the 'register' button.
   - Then: I can hear alarm whenever arbeit announcement on that time is posted on bulletin.

### 선호하는 알바/연구 종류 등록
- Feature: register one's preferred arbeit type or research/survey topic 
- Scenario: I want to get alarm on physics tutoring notice. 
- Acceptance Test:
   - Given: I am on the 'my page'.
   - When: I select preferred arbeit type 'tutoring' and click the 'register' button.
   - Then: I can hear alarm whenever tutoring arbeit announcement is posted on bulletin.

### 알바 업체/연구실 리뷰 및 평점 등록
- Feature: review and rate stars on enterprise or research institute after arbeit.
- Scenario: I did part-time work through TaDa, but the enterprise paid me less than original notice. I want to let people who would like to work here know this. 
- Acceptance Test:
   - Given: I am on the review section on 'enterprise page'.
   - When: I rate starts on the enterprise and write review my experience, and click 'register' button.
   - Then: I see my review on the page and star is updated. 

### 포스트 정렬
- Feature: sort posts according to some criteria chosen by user.  
- Scenario: I want to respond to the survey in the order that the expected value of compensation is large. 
- Acceptance Test:
   - Given: I am on the bulletin board.
   - When: I choose one sorting criterion. 
   - Then: I get a list of posts sorted by the chosen criterion.

### 포스트 필터링
- Feature: filter posts by some labels chosen by user. 
- Scenario: I want to get job which workplace is located only inside campus, not outside. 
- Acceptance Test:
   - Given: I am on the bulletin board.
   - When: I choose one filtering label. 
   - Then: I get a list of posts filtered by the chosen label.

# User Interface Requirements
![first_ui](https://user-images.githubusercontent.com/36505122/46468646-f1b27500-c80b-11e8-9a20-24edde66a5a2.jpg)

