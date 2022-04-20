## Week 1 Entry: 2/21 - 2/28
&nbsp; This week, I read up on SAML documentation and the core concepts of identity and access management, and I took some notes of my learning here [SAML-notes.pdf](https://github.com/listeph/oss-repo-template/files/8255699/SAML-notes.pdf). I now better understand how when SAML is integrated into the RPI network, Submitty would be required to tie into this setup or risk losing its ability to operate outside the firewall. Next week, my plan is to research the use of SAML 2.0 SSO with Shibboleth (RPI) as the IdP and Submitty as the SP specifically. I'd like to set up a [Shibboleth SAML SP Demo](https://github.com/winstonhong/Shibboleth-SAML-IdP-and-SP), experimenting with replacing the SP side of the application with Submitty. I'd also like to research XML parser and SAML libraries available in PHP.

## Week 2 Entry: 2/28 - 3/07
&nbsp; This week, I learned that someone else on the Submitty team with more security experience started and made significant progress the issue [#7652](https://github.com/Submitty/Submitty/issues/7652) to integrate SAML 2.0 authentication support. As a result, I'm shifting my focus towards my stretch goal issue [#7474](https://github.com/Submitty/Submitty/issues/7474) which adds a column for registration type in the database `user` table. This will help Submitty manage ungraded students (such as students that are auditing or withdrawn from a course) on pages like Managing Enrollment, Rainbow Grades, and TA Grading Statistics. I have updated my main Wiki page to reflect this.

## Week 3 Entry: 3/07-3/14
Spring break!

## Week 4 Entry: 3/14-3/21
&nbsp; I started looking into [database migrations on Submitty](https://submitty.org/developer/development_instructions/migrations). I learned that creation migration files for `course`, `master`, and `system` databases are different. Since we are just adding a column to track ungraded students for each class, I am just altering the `course` database. As a result I added an `up` migrator function that adds the `registration_type` column to the `users` if it does not already exist (in case the `up` function is called again after a `down`).

&nbsp; In addition, since we currently only want to allow the values 'graded', 'audit', or 'withdrawn' for this column, I drop and re-add a `check_registration_type` constraint on each call to `up`.

&nbsp; There is no corresponding logic in the `down` migrator function because it would not be desirable behavior to delete the column's data in case we want to return to this state in the future. The `down` function is only used to undo necessary changes to make earlier versions of Submitty work.

## Week 5 Entry: 3/21-3/28
&nbsp; I have started using the new database column to display this `registration_type` column value under Manage Enrollment Instructor UI page (accessible from the sidebar). I'm still working on allowing the editing of this value under this panel, and will likely be ready to open a PR for this feature next week.

## Lab 9 Checkpoint 0 Entry: 4/1
&nbsp; There are real complications of Open Source Software that arise from needing to manage community rather than just the technical details. An example of this is the MongoDB Community Server license change from AGPLv3 to a new license type they created called a Server Side Public License (SSPL). The complications of this action are described in [Percona's article from 2018](https://www.percona.com/blog/2018/10/18/percona-statement-on-mongodb-community-server-license-change/#:~:text=MongoDB%2C%20Inc.%20announced%20it%20has%20elected%20to%20change,license%20better%20suited%20for%20the%20age%20of%20Software-as-a-Service.). The article states that although MongoDB Inc. is fully within their rights to change the license at any time, making the change effective immediately with their announcement does not give users enough time to review the use of a new license that is not approved as open source yet. A year later, Percona published [a new article](https://www.percona.com/blog/2020/06/16/why-is-mongodbs-sspl-bad-for-you/) going as far as calling MongoDB a "reluctant open source company" for choosing a more restrictive GPL license AGPLv3 in the first place. Percona highlights that other companies are moving away from GPL / copyleft licenses to more permissive ones. This article doesn't agree with MongoDB's new SSPL license either, which requires anyone who wants to offer MongoDB as a DBaaS to either release all surrounding infrastructure as SSPL or get a commercial license from MongoDB. While I don't agree with the article for attacking MongoDB for being a "reluctant open source company" because it has its rights to do what's within their best business interests, I do agree that they could have been more considerate of users by giving them more time to adjust to the new SSPL license with reasonable notice.

## Week 6 Entry: 3/28-4/4
I have pushed a draft [PR #7808](https://github.com/Submitty/Submitty/pull/7808) that adds the new `registration_type` column to the course database's `users` table and allows for the editing of this value from the Managing Students page. The added column has a constraint for values such that it can either be 'graded' (default), 'audit', or 'withdrawn'. 
Before I open this PR for review, I want to:
- discuss with our PM Professor Cutler about the usage of this database column (is it only for rainbow grades + TA grading stats
- discuss about the value of this column for graders (users with access level < 4) since they are not graded regardless --> she suggested having a new value 'staff' but how does this tie into the usage of this column? How is this different from access level -- don't want the column functionalities to overlap
- allow for the bulk assignment of this registration type for users through Managing Students CSV upload (+ default assign 'staff' (?) value for Managing Graders)

## Week 7 Entry: 4/4-4/11
After discussing with Professor Cutler, I have gotten answers to my questions from last week:
> My main purpose for adding this is rainbow grades.  We need the column in the database [focus on this for this PR], the data correctly inserted by the sysadmins registration import script, and then exported with “generate grade summaries” [if you can do this step too, that’d be great] and then I’ll tweak the rainbow grades code [last step, another PR]..

> Keep it as separate (redundant) data.  We leave it to instructors how they want to manipulate and use the data values for people in their course.  I make a “staff” registration section, but not all instructors choose to do that.  Sometimes we remove a TA from our course (and they should lose access to confidential student info), but they might still have the “staff” registration bit.  I think we may also want empty string as a valid registration status.  I don’t think I can give you the perfect design now.  After we start using it we may add more or modify the options.

Based on our discussion, I felt that the design makes sense that there will be four `registration_type` values: 'graded', 'audit', 'withdrawn', and 'staff'. Students will default to a 'graded' registration type while graders will default to a 'staff' registration type. In addition, the modal UI / CSV upload features for editing registration type should likewise only be for Manage Students. Manage Graders will not display this column explicitly on the table since graders can only be assigned to 'staff'.

## Week 8 Entry: 4/11-4/18
I have opened [PR #7808](https://github.com/Submitty/Submitty/pull/7808) for review which
- Adds a `registration_type` column to course_db's users table, which is constrained to values 'graded' (default), 'audit', 'withdrawn', and 'staff'
- Displays new registration type value in Managing Students tab (Instructor UI). Registration type is not displayed for Managing Graders because they would all just be "staff". ![sample](https://user-images.githubusercontent.com/43322572/164316734-065976c5-4cb3-4c84-afb3-ba69fe690277.png)
- Allows editing of registration type on edit student form. If the user's `group` is changed to be a grader or instructor, then the dropdown disappears because the registration type will default to 'staff'.  ![edit user form](https://user-images.githubusercontent.com/43322572/162062937-c6778187-9a43-4520-93d7-8fe4ad7de414.png)
- Enables the bulk-upload of (optional) registration type column in Managing Students. If the column is left empty for a new user, the registration type will default to 'graded'. For the bulk-upload of Managing Graders, users are automatically defaulted to 'staff' registration type.

## Week 9 Entry: 4/19-4/26
This week the goal is to open a PR to enable the export of registration type data in "generate grade summaries".