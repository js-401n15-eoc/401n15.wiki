## Access Control (ACL)
- selective restrictions of resources (i.e. read, write, and execute permissions)
- need to limit access control based on credentials in RESTful APIs (see only content meant for you)
- use can be given token at signup and login to pass back to server on requests with access controls

## Application Flow and Access Control
- varying degrees of access based on user type and UI requirements
- CMS may do the following:
1. Allow admin users to create categories, content, manage user accounts, and run reports
2. Allow editor users to create, edit and delete existing content, but not see or manage user accounts
3. Allow guest users to access (read) content
Allow user users (logged in users) to access (read) content and apply a thumbs-up/down to content, but not change the actual content
- back end: manage login cycle, db, roles, authenticate, cdrud, maintain and reference capabilities,
restrict feature access

front end: initiate login, store login tokens as cookies, manage login state + capabilities, etc..
