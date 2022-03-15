## Overview
I'd like to evaluate Submitty as my open source project. I have already contributed to the project in previous semesters for RCOS, so this will give me more time to focus on feature development or code refactoring rather than on onboarding / setting up my development environment. I also like that it means I'm working on a product that I myself am using daily, so I can think both like a developer and a user!

## Repo
Repo link [here](https://github.com/Submitty/Submitty) and it is under [BSD 3-Clause License](https://github.com/Submitty/Submitty/blob/master/LICENSE.md)

## Overall Team Goal
This semester, we plan on contributing to the Github issues list, but there won't be much overlap between the features worked on between members. Our main feature priorities as a team this semester are late days refactoring, Lichen plagiarism detection, course management CSV uploads, course materials debugging, and Docker setup scripts.

## Personal Semester Goals
This semester for OSS, I plan on working to integrate SAML authentication support to Submitty as well as creating a new column in the database for tracking ungraded students. This is distinct from what I'm working on for RCOS, which is improving the CSV upload feature available for managing enrollment through the instructor UI. This is my 2-month plan as outlined by the anticipated workflow in Issue #7652
- Week 1: read up on Shibboleth and SAML documentation and core concepts
- Week 4: set up an IdP instance in Vagrant
- Week 7: get SAML authentication working on Submitty by creating a SamlAuthentication class under site/app/authentication, and creating an intermediate IdP endpoint during user login 
- Week 9: document steps of getting SP metadata to provide to IdP
- Week 10: integrate with RPI for production → generate metadata.xml from Submitty to give to sysadmins and get details on SAML assertions structure