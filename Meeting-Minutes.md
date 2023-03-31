# Meeting Minutes

## Meeting 1 (January 24th, 2023) ~1hr
### Meeting summary:
- sprint 1 tasks were assigned to all team members
- brainstorming about possible languages/technologies to be used in the project
- compiled questions to ask the project coordinator
- tech to be used in the project will be confirmed in Meeting 2

### Distribution of Parts for Sprint 1
_Based on the Grading excel files for sprint 1:_
1. **[Lachezara]** Update the readme.md to show: 
   - the info of your team members (real name and GitHub user name, role/Strengths of the member in the project)
   - what languages & techniques do you plan to use (if haven't decided, then write sth like TBD)
2. **[Megan]** Update the readme.md to show the description / objective / core features of the project
3. **[EVERYONE]** Document your meeting at the wiki page (recommended) of your repo or under the issues. (at least one meeting)
4. **[Lache, Sahana, Inas, Suha]** Create/document high-level user stories for 4 core features
5. **[Lache, Sahana, Inas, Suha]** Finish the tasks before the DDL and create some issues (a few sub user story of core features/story cards) under the milestone of the next sprint 
(you can still commit after the DDL if the changes you do are beyond the requirement of this sprint)
6. **[EVERYONE]** Meaningful commits description
   - Most of the commit messages are meaningful and correctly describe the commit
7. **[EVERYONE]** commits referenced with issue numbers
   - Have at least one commit referenced with an issue
8. **[EVERYONE]** Do pull requests & review them.
9. **[EVERYONE]** Assign some pull request / issue to members to work on them & everyone should participate in the contributions (i.e., we are able to see the contribution somewhere in your repo)

### Brainstorming 
#### Languages to be used:
- ideas:
  - Python - might be easier to use/learn in a short period of time
  - C# - might be harder to learn in the semester
  - Basic web dev stuff (HTML, CSS?)
#### Types of users
- employers
- students
- other candidates
- admin 

### Additional Notes
- discord being used as the means for communication and sending important documents to the team.
- questions to ask the project coordinator have been noted outside of the meeting minutes -> Inas will reach out
- tentative deadline to get assigned sprint 1 tasks done: **Jan 30 - Jan 31**

## Meeting 2
### Meeting summary:
- finalized everyone's role in the project
- discussed the uses of git in the project
- going through the last tasks required for sprint 1
### Everyone's roles
- Megan: Full-Stack Developer, Technical Lead
- Inas: Business Analyst, Full-Stack Developer
- Sahana: UI/UX Designer, Frontend Designer
- Suha: QA Lead, Backend Developer
- Lachezara: Project Manager, Full-Stack Developer
### Things to do:
- create pull request for the `ReadME.md` -> Megan
- assign user stories to team members
- discuss the organization/format of the project
- create more meaningful commits when doing readme.me commits
### Brainstorming
- login function (frontend/backend)
- email notification (backend component)
-------
- creating a commit while doing pull request
- assigning issue numbers to commits/pull requests
### Questions
- scope of a commit for the project
  - project guidelines: does everyone one have to do a commit
- creating a commit while doing pull request
## Meeting 3
### Features focused on
_The features that the group will work on is:_
- Feature 2: Adding and manage postings to the System by the Employers
- Feature 4: Creating and Managing Student Profile 
### Page breakdown
_Here are the HTML pages that need to be created for the features prioritized in sprint 2._
- Feature 2:
  - dashboard page that all postings that employer made
  - new/edit posting page
- Feature 4: 
  - login page with a link signup
  - signup page 
  - profile page with edit button that leads you to edit profile
  - edit profile page 
### Brainstorming
- Backend: Python, mySQL
- Frontend: HTML, CSS, JavaScript, React? 


## Meeting 4 (February 14, 2023)
### Summary of Meeting
- discussed general attributes to appear on the page
- decided on a database
- showing of frontend design of feature 2
### Potential Company Name/Logo
Name suggestion:
- LinkedOut
Further discussions later - to be decided for the end of the week
### Database 
We will be using the built-in databased on Python, SQLite. Structurally similar to SQL and we would need to create at least 5 tables:
- all login info 
- job postings
- candidate user profiles
### Attributes on chosen features
**Feature 2: Job Posting Management**
_dashboard page_
- each posting would be a row of a table
  -> job name
  -> company of employment
  -> job description
  -> qualifications
  -> work location (hybrid, online or in person)
  -> salary
  -> person of contact
  -> creation date
_page for accepting/editing job posting info_
- form will have the following fields:
  -> job name
  -> company of employment
  -> job description
  -> qualifications
  -> work location (hybrid, online or in person)
  -> salary
  -> person of contact
  -> creation date
**Feature 4 - Profile creation**
_profile section_
- profile pic
- contact info (email)
- portfolio link
- bio
- job history
- skills
- edit button
_signup section:_
- full name
- email
- password
- user type (candidate or employee)

## Meeting 5 (2023-02-26)
### Additional 3 features
- search bar
- add tags to job postings
- filter by tags<br>
Inas will be messaging the project coordinator to get approval of the additional features
### Next planned meeting
Tuesday at 7pm
### Tasks to do:
- Story points
- User story -> task breakdowns
- Issues for sprint 3
- Acceptance test to be started
### Flask reminders:
- HTML pages should be stored in a folder called "template"
- CSS file should be stored in "static"
### Tasks done in this meeting:
- Story points dhave been assigned to user stories
### Backend tasks:
- Login (user authentication)
- Signup (add data to database table)
- Create profile (uses userProfiles, WorkExperiences)
- Employer Dashboard (uses LoginInfo, JobPostings)

## Meeting 6 (2023-03-12)
### Pages to implement
- 2 Admin Pages
- 1 Employer Candidate Page (see candidates and select one for interview)
- 1 Notification Page (+ Database table for notifs + add notif icon to header
- 1 Brose Postings Page

### Page Distribution Backend:
- 2 Admin Pages (1 for User Profiles and 1 for Postings) [2 Admin Funcs; User Profiles + Postings; CRUD] <-- Inas
- 1 Employer Candidates Page (see candidates and select, new col in database for selected candidate) [2 Backend Funcs; See Candidate + Select Candidate] <-- Suha (tentative)
- 1 Notification Page (+ Database table for notifs + add notif icon to header) [1 Backend Func; Show Notifications] <-- Lache 
- 1 Browse Postings Page (2 version: Employer w/ CRUD; User w/ View Details) [2 Backend Func; 1 for Employer w/ CRUD + 1 for User w/ View Details] <- Suha
- 1 Job Posting Info (for Candidate) [1 Backend Func; Display Info + Apply (Post)] <-- Lache

### Page Distribution Frontend:
- megan -> Admin Pages, Edit Job Posting page (employer)
- sahana -> View job posting (candidate), description page (candidate), Application page (candidate), notification page

### Problems:
- Core #4 resume doesnt load from profile.

### Database Additions (megan):
- 1 New Notifications Table (1 notifKey, 1 userID, 1 message, 1 dateSent (if date obj exists in Python))
- 1 New Job Applicants Table
- 1 New column in Job Postings for 'selectedCandidate'

## Meeting 7 (2023-03-31)

-test automation/ acceptance test -(sahana)
-tags: remote, hybrid, in person, full time, part time, internship

Frontend:
-submit feedback page for student and employer
-view feedback page for admin
-feedback button in footer
-fixing footer on every page
-for admin, view feedback in navbar
-add and edit job posting pages should have tags
-added column for tag for employer job dashboard
-added info for tag in candidate view job posting (lache)
-added info for tag in view job description (lache)

-Bug- profile page navbar icons dont work 
-Bug- fixing search inputs on view jobs page 

Backend: 
-Searching by name (js) (meg)
-add function from apply to job applicant table (Lache)
-test website in every way and give errors and create bugs (lache)
-create table database for feedback 
-add column in job posting table for tags
-implement backend for feedback (suha)
-implementing tags for job posting (lache)

