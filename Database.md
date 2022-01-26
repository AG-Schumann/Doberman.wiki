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

Doberman uses one database per experiment, with a number of collections containing various things.

#### Devices

Each readout device needs one entry in this collection. Each entry should look like this:

    {
        "name" : <device name here>,
        "status" : "offline",
        "address" : {
                "ip" : "192.168.131.22",
                "port" : 5000
        },
        "additional_params": {
            "key": "value"
        },
        "commands" : [
                {
                        "pattern" : "set setpoint <value>",
                        "example" : "set setpoint 182.1"
                }
        ],
        "host" : "calliope",
        "sensors" : {
                "T_LAB_01" : "READ:tc1",
                "T_LAB_02" : "READ:tc2",
                "W_LAB_01" : "READ:heat1"
        },
    }

What the fields mean:
* `name`: a unique name for this device. If you have multiple identical devices, append numbers. Doberman knows that both `iseries1` and `iseries2` use the `iseries` plugin.
* `status`: either `online` or `offline`. The current status of the readout.
* `address`: how Doberman should connect to this device. Plugins inheriting from `Doberman.LANDevice` must specify `ip` and `port` fields, plugins inheriting from `Doberman.SerialDevice` must specify `tty` and `baud` fields. Plugins inheriting from other base classes don't need to specify anything, so the field can be left empty (it must exist, though)
* `additional_params`: optional, any additional parameters for the plugin. These are loaded as attributes, so the plugin code can reference `self.key`.
* `commands`: optional, a list of dictionaries that contain info about the commands this device accepts. Not used by Doberman, but is really useful for displaying on the website.
* `host`: the hostname of the computer where the Doberman instance runs that reads this device out.
* `sensors`: a dictionary of all the sensors this device has. The keys should be the names of the sensors, the values should be the commands that the device understands.
Doberman will add a few extra fields for internal use but these are the minimum that must be specified.

Index this collection on the `name` field.