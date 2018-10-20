_SoHwakAl(www.snutada.com)_

_Design and Planning Document_

_Rev. 1.0 2018-10-11 - initial version_

# System Architecture

# Design Details

## Models
This is our relational schema diagram. We will apply this for back-end django models.

![models](https://user-images.githubusercontent.com/29042678/47260292-c27e5200-d4f3-11e8-97cd-a07fbba68e35.JPG)

Each rectangle is schema, composed of attributes and methods for the model.

Underlined attribute is the primary key for each schema. For instance, 'id' attribute in 'User' schema is primary key, and 'id' & 'user_id' attribute make up primary key for 'Survey_response' schema.

Arrow means foreign key constraints. For example, 'id' attribute in 'Survey_question' schema references 'survey_id' attribute in 'Post_survey' schema.

There are sufficient discussion of dividing 'User' schema into 'User', 'Employee_preference', 'Employer_introduction' and separating 'Star&Comments' from posts(subordinate to 'Employer', not each posts).

We are still arguing about the data type of timezone in 'Employee_preference', 'Post_arbeit', 'Post_research' and response in 'survey-response', and this parts can be changed in subsequent sprints.  

# Implementation Plan

# Testing Plan