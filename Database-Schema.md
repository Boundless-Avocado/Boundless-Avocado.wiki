Here's our first swing at designing the database schema:

![database schema whiteboard](https://cloud.githubusercontent.com/assets/6340841/5862874/543f46f0-a22a-11e4-9b19-ed644ad2652b.jpg)

`memberships` is a join table connecting `groups` and `users` in a many-to-many relationship

------------

We use Sequelize as an ORM for querying, which connects to a SQLite database for simplicity in local dev and deployment.

------------

#### Updates

`memberships` table also has a column `active`, which is a boolean, defaults to `true`. To leave groups, just flip that boolean to maintain a record of past group membership.

And there's a `pings` table that stores a record of each groups pings and which user sent the ping.