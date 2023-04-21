This page includes all the meeting minutes for this project.
# Meeting #1 January 12, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This meeting consisted of initial discussions on the tech stack. The technologies are listed below.

**Database**  
(James)  
* Postgresql

**Backend**  
(James, Ghaith, Tony, Chad, Kenny, Zi Hao)
* Java Spring Boot
* Maven Package Manager

**Frontend**  
(Jan, Christina, Divleen, Tony, Chad, Kenny, Zi Hao)
* Thymeleaf
* Tailwind

**Deployment**  
(James, Ghaith)  
* Render
* Docker

**Testing Tools**  
* JUnit
* Github Actions

**Task Division**
* Vision Document + Readme : Divleen, Tony
* User Stories + Risk Assessment and RMP + Release Plan : Kenny, Zi Hao
* SAD : Ghaith, Christina
* Running Prototype + UI prototypes for Sprint 2 + Github Organization : Jan, Chad
* Testing + Initial Backend Setup: James
* Testing Plan (Sprint 2) + Sprint 1 Retrospective: Christina
* Final Revision + Submission: Christina

Issue Tracker : Github  
Internal Deadline: 23 January, 2023

***

# Meeting #2 January 19, 2023 - 20:30 
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

* Discussed general setup of the project on GitHub, cloning and organization.
* Discussed testing code and confirmed that 80% of code coverage was achieved. 
* Discussed UI Mockup design.
* Agreed on Story Points of each epic story.
* Discussed each person achievement, tasks that they will need to do and any blockers if exist. 
 


Issue Tracker : Github  
Internal Deadline: 23 January, 2023

***

# Meeting #3 January 27, 2023 - 20:50
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

Discussed sprint 2 task division and future sprints tasks.

**Sprint 2 Task Division**
- Finish login:
	- Integrate Google SSO (James)
	- Allow users to register as companies (James)
	- Admin account creation screen (Divleen)
	- Password reset form (Divleen)
	- Password restrictions (James)
- Companies mark recruiters: (Zi Hao)
	- If you're logged in as a company, you can mark a candidate as a recruiter
	- You can also unmark recruiters to make them candidates again
- Networking system: (Chad, Ghaith, Kenny)
	- If logged in as a recruiter or candidate you can send connection request
	- View accept/deny connection requests
	- Unconnect with people
	- Search for other users (including recruiters/candidates/companies) (by name)
- Profile page: (Jan, Christina)
	- Edit Candidate/recruiter profile (except profile picture)
	- Edit Company profile (except profile picture)
- Job creation: (Tony)
	- If you're a recruiter create job postings (internal postings or links to 3rd aprty site)
	- Allow edit/delete of job postings
- Misc:
	- Deployment (Ghaith)
	- Integrate testing/PMD with Github Actions (James)
- Documentation:
	- 3, 7: Christina
	- 1: Tony, Divleen
	- 2, 4, 8: Kenny, Zi Hao
	- 10: Chad
	- 9: Jan

**Future Sprints**
- Style many pages (logout, 404, a bunch of stuff from this sprint, etc.)
- Fix broken links

**Internal Deadline**
- Internal deadline: February 13th
- Presentation: February 16th

Contact James for backend issues and Jan for frontend issues.

***
# Meeting #4 February 2, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This meeting consisted of Q&A between team members, brainstorming the release plan for sprint#3 and round table of our progress for sprint #2.

**Sprint 3 Release Plan**

- User story #4 Job searching.
- Finishing User story #9 Management of jobs (recruiter).
- Finishing  Profile ( picture, default cover letter, default resume).
- Notification system user story #5.

***
# Meeting #5 February 9, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This meeting was a mid-sprint check-in to review the current sprint 2 progress. There was a Q&A between members and we went over each member's work done and issues for Sprint #2. A summary of things that each member discussed:
- James finished his parts (login with SSO, register as companies, set pass to minimum 8 length) - no issues.
- Jan is 90% done with his parts, just needs to push change - no issues.
- Zi Hao finished the backend "marking" feature, but the "unmarking" is to do. Next sprint can start working on the front-end for this feature.
- Chad created the PR for the frontend of the Networking page - the PR needs to be reviewed before merging to main.
- Kenny finished the "make connection" feature - merged it to main.
- Ghaith worked on deploying the application on Render by containerizing it using Docker
- Christina finishing up the user profile page - no issues.
- Divleen finished the admin account creation screen - merged it to main.
- Tony implemented the "create job posting" and created the PR. Needs to do the edit and delete feature.

Other Discussion Point:
- Start using JavaDoc to generate source code documentation
- Each member should record their own Start/Finish dates of their worked features on the Release Plan Excel Sheet


***
# Meeting #6 February 17, 2023 - 21:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This meeting concludes the sprint #2. We discussed the sprint #3 task division, and future sprints:

- PR Reviewers for Backend:
Ghaith, Kenny, and Zi Hao

- PR Reviewers for Frontend:
Jan, Christina, and Divleen

- Debuggers:
Ghaith, Kenny, and Divleen

- Backend Task Distribution
  - James
    - Fix SSO Validation
    - Fix profile page bug
    - Add both for profile + company profile  picture upload + description
  - Chad
    - Password reset + put questions on register 
    - Fix profile page bug
    - Add both for profile + company profile  picture upload + description
  - Ghaith
    - Search results shouldn’t show admin users
    - Chat with connected users in real-time
    - Notification system user story
  - Kenny
    - Apply to jobs, application
    - Differentiate job postings third party
    - Indicate mandatory application documents
  - Zi Hao
    - Apply to jobs, application
    - Differentiate job postings third party
    - Indicate mandatory application documents
  - Tony
    - Allow edit/delete of job postings + job listing page

- Front Task Distribution
  - Zi Hao
    - Mark/unmark recruiters
  - Divleen
    - Password reset form + front end of registration (add password confirm box)
    - Style job creation (go to /createjob), job view page (go to /job/1) after it is saved
  - Christina
    - Edit Candidate/recruiter profile: front-end field checks
    - Company: front end field checks
    - If logged in as a recruiter or candidate or company, you can send a connection request

- Bugs to fix by Jan
   - Fix the button of the edit profile when I am checking someone’s else profile
   - Website responsiveness 
   - Fix broken links when we style the pages(navbar)  
   - Put log out button in navbar when logged in 
   - Home page buttons (to eg create job) should redirect to login if user is not logged in. If he is logged in but not a recruiter, that button should not appear. (same for other buttons)
   - Change navbar what need to appear for recruiter not appear in candidate  
   - In signup page, link to register page should work
   - When you scroll all the way down, sometimes there’s a blank band under the footer
   - Cleaning Footer links 


- Documentation 
   - 3 => completed by Christina and Ghaith - review by James diagrams + text  
   - 10 => completed by James => add Jacoco pics + pics of examples test cases
   - 9 => completed by Jan
   - 1 => completed by Divleen - reviewed by Christina 
   - 2,4,8 completed by Zi Hao, Kenny - review only 4 by tony 

- Future Sprints
   - display job on recruiter
   - 404 page
   - Search job 
   - Admin dashboard + banning + reviewing messages 	
   - Job searching preferences
   - Save job postings
   - Style many pages (log out, register, 404, a bunch of stuff from this sprint, etc)
   - Fix broken links when we style the pages

***
# Meeting #7 February 24, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This was the first meeting of sprint #3 to discuss the progress done so far.

- James: Fixed the Google SSO authentication bug
- Christina: Almost done with showing the logout button in the navbar when the user is signed in

During the meeting, it was reconfirmed that the additional features for this application will:
- Job saving
- Having a company page

The meeting concluded with assigning the following tasks for spring 4:
- Encryption
- Job Frontend Implementation
- Finish the notification system


***
# Meeting #8 March 02, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This was the first meeting of sprint #3 to discuss the progress done so far.

all developers are almost done with their parts, except tony's still needs to do edit page of job posting
developers discussed other potential bugs and other features that need to be implemented. 


The meeting concluded with assigning the following tasks for spring 4:
- Encryption
- Job Frontend Implementation
- other notification types such as jobs and friends 
- do suggested jobs feature 
- document upload 


***
# Meeting #9 March 09, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

Other Issues
- documents to be submitted Saturday, 11/03/2023

Sprint Planning for Sprint #4
- Verification of companies
- File uploading
- Job filtering, bookmarking, and notifications
- Harassment reporting, warning, and banning
- Admin dashboard
- Settings page
- Additional frontend pages
- Responsiveness
- Localization
- Bug fixes
- Smaller, less important issues moved to Sprint #5

**Internal Deadline**
- Internal deadline: March 25th
- Presentation: April 1st

***
# Meeting #10 March 16, 2023 - 17:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

- Tests have been written by Chad for the notification system
- James will investigate in UpdateAppUserProfileControllerTest
- It was decided to make presentation slides for the sprint 4 demo
- Responsiveness for the site will be made for any browser side down to the iPhone screen size (412 pixels)
- It was decided that when a recruiter visits an external job posting page, they should see an apply button in addition to edit and delete
- The purpose of users being able to save job search filters was clarified as being needed in the job recommendation system
- The next team meeting was decided to take place on March 23 at 4:00 PM

***
# Meeting #11 March 23, 2023 - 16:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

This meeting consisted of a round table of what has been completed for spring #4 and scheduling future meetings.

- Everything on the backend has been completed, except for Tony's.
- Frontend is mostly done.
- Meetings in general should be at 8:00 PM.
- Exceptionally, there will be a meeting on April 7th at 5:30 PM.

***
# Meeting #12 March 30, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

- Backend completed
- Frontend mostly completed
- Recommended jobs through notifications
- Check responsiveness with TA
- Unknown bug with jobs page
- Everyone must do self-assessment
- James needs to add Jacoco screenshots

Sprint 5: 
- Internal deadline: 16 April
- Demo time: 27 April 4:00 pm
- Presentation practice: 20 April 8:00 pm

***
# Meeting #13 April 13, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

- Backend completed
- Frontend mostly done
- Language option to be removed from the navbar drop-down
- New bugs should be communicated to the group so that people can be assigned to them
- Documentation should also be finished by April 16

Sprint 5: 
- Internal deadline: April 16
- Demo : 27 April 4:00 pm
- Presentation practice: 20 April 8:00 pm

***
# Meeting #14 April 20, 2023 - 20:00
**Participants**

Jan Ong, James Partsafas, Christina Darstbanian, Ghaith Chrit, Tony Yang, Divleen Kaur Ahluwalia, Kenny Phan, Chad Buck, Zi Hao Tan

- Practice PPT.
- Discuss latest update on the bugs and if everything is done
- Finalise decisions regarding un-verifying a company (unverified all recruiters and delete all posted jobs).
- Verify that deployment is up-to-date.

***
# Meeting Minute Contributors
* Meeting Minutes #1 : Divleen Ahluwalia
* Meeting Minutes #2 : Christina Darstbanian
* Meeting Minutes #3 : Tony Yang
* Meeting Minutes #4 : Zi Hao Tan
* Meeting Minutes #5 : Kenny Phan
* Meeting Minutes #6 : Kenny Phan
* Meeting Minutes #7 : Ghaith Chrit
* Meeting Minutes #8 : Christina Darstbanian
* Meeting Minutes #9 : Jan Ong
* Meeting Minutes #10 : James Partsafas
* Meeting Minutes #11 : Zi Hao Tan
* Meeting Minutes #12 : Tony Yang
* Meeting Minutes #13 : Divleen Ahluwalia
* Meeting Minutes #14 : Ghaith Chrit