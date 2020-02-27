[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 14 Reading: Access Control (ACL)

### Access Controls restrict features:
  - Computer files use read, write, and execute permissions based on who's doing what
  - Websites check user credentials
  - RESTful APIs have different access between internal and external devs and users

### Application Flow and Access Control
  - Control Management system
    - admin may have full CRUD, editor might have CRUD without user access, users might have read only with updating comments
  - API Layer
    - login cycle with the front end app
    - User DB, user Roles, user Authentication
    - CMS for Role Based Access Controls
    - Express & Mongoose for Restrictions
  - Client Layer
    - Login
    - tokens as cookies
    - Hide/show/alter
    - Front end behavior differences based on Access Controls

### Video
[youtube](https://www.youtube.com/watch?v=C4NP8Eon3cA)

### Extra Reading
[rbac](https://www.csoonline.com/article/3060780/5-steps-to-simple-role-based-access-control.html)
