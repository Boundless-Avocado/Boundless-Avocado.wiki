### Groups:

#### Browse all groups — GET /api/groups/
* *response body:* array of all groups

#### Creates a new group — POST /api/groups/
* *request body:* {name: GROUPNAME}

#### List all members of a group — GET /api/groups/:group/

#### Join a particular group — POST /api/groups/:group
* *request body:* {username: USER}

#### See a groups history of pings — GET /api/groups/:group/pings

#### Ping every member of the group — POST /api/groups/:group/pings/


### Users:


### Clients:

#### Send sms data from Twilio — POST /api/clients/twilio

#### Send email data from Sendgrid - POST /api/clients/sendgrid

-------

### Out-of-date

![REST API addresses](https://cloud.githubusercontent.com/assets/6340841/5862943/d45ad9bc-a22a-11e4-836c-c593add585cc.jpg)

This image illustrates REST API we've defined so far.

Items in brackets represent variable input.