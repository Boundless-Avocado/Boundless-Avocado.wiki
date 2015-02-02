### Groups:

#### Browse all groups — GET /api/groups/
* response body: array of all group objects

#### Creates a new group — POST /api/groups/
* request body: `{name: *GROUPNAME*, username: *USERNAME*}`

#### List all members of a group — GET /api/groups/:group/
* response body: array of member objects in that group

#### Join a particular group — POST /api/groups/:group/
* request body: `{username: *USER*}`

#### See a groups history of pings — GET /api/groups/:group/pings/
* response body: array of ping objects for that group

#### Ping every member of the group — POST /api/groups/:group/pings/
* request body: `{username: *USER*}`

------------

### Users:

#### List all users — GET /api/users/
* response body: array of all user objects

#### Create a new user — POST /api/users/
* request body: `{username: *USERNAME*, phone: *10-digit-number*, email: *emailAddress*}`

#### Get all of users memberships — GET /api/users/:user/groups/
* response body: array of groups that user belongs to

------------

### Clients:

#### Send sms data from Twilio — POST /api/clients/twilio/

#### Send email data from Sendgrid - POST /api/clients/sendgrid/

------------

### Out-of-date

![REST API addresses](https://cloud.githubusercontent.com/assets/6340841/5862943/d45ad9bc-a22a-11e4-836c-c593add585cc.jpg)

This image illustrates REST API we've defined so far.

Items in brackets represent variable input.