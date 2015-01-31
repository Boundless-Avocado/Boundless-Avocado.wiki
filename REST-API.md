### POST /api/groups/
Creates a new group
* *request body:* {name: GROUPNAME}

### GET /api/groups/
Browse all groups
* *response body:* array of all groups

### POST /api/groups/:group
Join a particular group
* *request body:* {username: USER}

### POST /api/groups/:group/pings/
Ping every member of the group

![REST API addresses](https://cloud.githubusercontent.com/assets/6340841/5862943/d45ad9bc-a22a-11e4-836c-c593add585cc.jpg)

This image illustrates REST API we've defined so far.

Items in brackets represent variable input.