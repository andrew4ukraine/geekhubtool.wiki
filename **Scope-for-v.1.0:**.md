**Registration flow**
***
Registration => Activation => Interview => Admission test => Approve.

* Registration - initiated by users or admin, requires basic profile info, select course, emails sent to the user

* Activation - initiated by an admin, assign admission tests to users, set date/time of completeness, activate/cancel action
* Interview - admission test reviewed and marked as passed, message about interview sent, interview comments included into profile, user status changed to Approved
* Admission test - completed by user, only for selected user/course, status (active/completed/failed/expired/passed), results can be reviewed.
* Approve - completed by admin, user chases role to student.

**1. Sign up/Log in**<br>
User should be able to signup/login from Home page (login/pass for now. no OpenID for now)

**2. Manage users**<br>
Page where admin can create/edit/remove users. Admin can also change user status and role, assign/change course/classroom/test.<br>
Roles are: admin, applicant, student, teacher.
User status: active/inactive (1,0)<br>
![](https://drive.google.com/file/d/0B0hZWM4dopgcVmltYkhoTTNwSEE/view?usp=sha)<br>
Applicant pages: profile, register for a course, tests(if assigned)<br>
Student pages: profile, register for a course, tests(if assigned), classroom <br>
Teacher pages:  profile, tests, classrooms, students.<br>
Admin pages: profile, courses, tests, classrooms, users<br>
mocks to be added.<br>

**3. Manage courses**<br>
Page where admin can create/edit/remove courses. Newly added courses should be available for all applicants

**4. Manage classrooms**<br>
Page where admin can create/edit/remove classroom. Classroom relates to courses and all roles of users.

**5. Manage tests**<br>
Page where admin can create/edit/remove tests. Tests relates to courses and all roles of users.