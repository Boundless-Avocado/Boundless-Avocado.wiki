Leave group
* toggle the active flag in the memberships table

Automate replies from Clients
* If user sends an email or sms that doesn't match syntax, send them a helpful reply

`HELP` command for clients
* teach new users how to use the clients

Command Line Client
* use something like [node-cli](https://www.npmjs.com/package/node-cli)

Version the api:
* e.g. **api/v1/** to ensure backwards compatibility with future breaking changes
* would increment to api/v2 , api/v3, etc on each breaking change

Password protected groups
* add a password to certain groups if they are private

Mute users
* permanent mute a user if they send too many pings
* view a list of users that you've muted in case you want to unmute.

Mute channels
* temporary mute a channel if it is too noisy

Invite users via clients
* Easier way to get friends onto the platform
* example: `INVITE 4158675809 basketball`
* then they get a message asking if they want to join the group

Location aware invitations
* don't send pings to people too far away

[Group descriptions](https://github.com/Boundless-Avocado/Boundless-Avocado/issues/15)
* May want to include short group descriptions to database
* Which users get to decide a group's Short Description? What happens when that user leaves?

Authentication & Security
* currently no passwords
* /signin/ page doesn't actually check if phone number is correct
* easy to fake username in POST requests
* GET'ing all user info @ `/api/users/` could reveal private information

Sign up via clients
* if you sms the Twilio number from an unknown phone number, it should reply:
   * what's your name?
   * what's your email?
* and create an account for you

Desktop notifications
* Using HTML5 / Chrome notifications to display
* Using Socket.io to keep open the persistent listening connection

Group Aliases
* a short alias to ping groups easier
* each user can set their own
* so user `David` might set the alias `bball` for `basketball`
  * then he can ping the group by just sending `bball`
  * set per-user, so less concerns about conflicts or needing to get agreement