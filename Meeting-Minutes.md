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
# Meeting Minute Contributors
* Meeting Minutes #1 : Divleen Ahluwalia
* Meeting Minutes #2 : Christina Darstbanian
* Meeting Minutes #3 : Tony Yang
* Meeting Minutes #4 : Zi Hao Tan
* Meeting Minutes #5 : Kenny Phan