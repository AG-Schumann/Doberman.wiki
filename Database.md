# The Databases

**This page:**
* MongoDB
  * General setup
  * Collections and their uses
* InfluxDB
  * General setup

## MongoDB

This database is used for storing configuration data (roughly 1 MB) and also logging messages and information about current alarms (will reach gigabytes after a few years of use)

### General setup

You'll need one account with read-write permissions that Doberman will use. It's also a good idea to have an admin/root account for various maintenance-related tasks, but Doberman doesn't need to know about it. Export the connection info as an environment variable: `export DOBERMAN_MONGO_URI="mongodb://${username}:${password}@${host}:${port}/admin"` so Doberman knows how to connect.

### Subdivision

There are two databases used per configured experiment, plus one that's common to all.