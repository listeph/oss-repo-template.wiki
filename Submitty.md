## Overview
I'd like to evaluate Submitty as my open source project. I have already contributed to the project in previous semesters for RCOS, so this will give me more time to focus on feature development or code refactoring rather than on onboarding / setting up my development environment. I also like that it means I'm working on a product that I myself am using daily, so I can think both like a developer and a user!

## Repo
Repo link [here](https://github.com/Submitty/Submitty) and it is under [BSD 3-Clause License](https://github.com/Submitty/Submitty/blob/master/LICENSE.md)

## Overall Team Goal
This semester, we plan on contributing to the Github issues list, but there won't be much overlap between the features worked on between members. Our main feature priorities as a team this semester are late days refactoring, Lichen plagiarism detection, course management CSV uploads, course materials debugging, and Docker setup scripts.

## Personal Semester Goals
This semester for OSS, I plan on working to creating a new `registration_type` column in the database for tracking ungraded students as described on [Issue #7474](https://github.com/Submitty/Submitty/issues/7474). This is distinct from what I'm working on for RCOS, which is improving the CSV upload feature available for managing enrollment through the instructor UI. This is my 1.5-month plan -- it is not a 2-month plan since I had to change issues in the middle of my project.
- Week 3-5: create database migration PR for new `registration_type` column, with appropriate triggers on other tables when updated, adding resulting tests if we have those in place for the database (I've never made a migration before so I will look into this!)
- Week 5-7: display this `registration_type` value under Manage Enrollment Instructor UI page and allow editing of this value under that panel
- Week 7-8: allow editing of a student's registration type in bulk through the CSV upload feature
- Week 8-10: make use of a student's registration type in Rainbow Grades when calculating and displaying grading statistics