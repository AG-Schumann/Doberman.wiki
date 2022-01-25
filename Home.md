Welcome to the Doberman wiki!
# Doberman

_2022-01-25_

**Table of Contents:**
1. Overview
2. Installation
3. Setup
4. Operation

***
## Overview
Doberman: Detector OBservation and Error Reporting Multiadaptive ApplicatioN: a generic slow-control application for small to medium experiments. Works great for O(10)-O(100) quantities but should scale to O(1000).

### Glossary
* **device** - A physical hardware module you attach to a computer or the network that can be communicated with. This module has at least one sensor attached to it.
* **sensor** - a thing that measures a quantity, for instance a pressure gauge or thermocouple.
* **plugin** - code that Doberman uses to communicate with a _device_.

***
## Installation
Installation tested for Ubuntu 18.04. YMMV.
### Anaconda
1. Download and install [Anaconda with python >=3.8](https://www.anaconda.com/products/individual).
2. Make yourself an environment with a fancy name (for instance, 'doberman'): `conda create -n <env_name>`. Packages will get installed later. You can get away without making an environment but it can complicate testing.

### MongoDB
1. Follow [the instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) to install and start MongoDB. You might want to change the default port that Mongo listens on to something other than the default 27017.
2. Make users with suitable roles. You'll want a generic account with read/write access for Doberman (and its plugins), an admin role, and possibly also a godmode role.
3. Connection info needs to be set as an environment variable: `export DOBERMAN_MONGO_URI="mongodb://${username}:${password}@${host}:${port}/admin` or equivalent.
4. You can use a cloud-based solution rather than hosting your own database, but the system will probably crash if there's any transient interruption in the external connection.

### InfluxDB
1. Follow [the instructions](https://portal.influxdata.com/downloads/) to download and setup InfluxDB.
2. Set up an organization and two buckets, one will hold the "general" data and one will host data from the system monitor. We recommend an infinite retention policy for the general data and something like 30 days for the system monitor (unless you want that data kept for longer). You'll also need to set up an access token.
3. Map these two buckets and retention policy to databases following [these steps](https://docs.influxdata.com/influxdb/v2.0/query-data/influxql/#map-unmapped-buckets).

### Doberman
1. Clone the git repo: `git clone https://github.com/AG-Schumann/Doberman.git`
2. Activate the environment (if you made one): `conda activate <environment name>`
3. Install the packages: `python setup.py develop`

Doberman assumes a certain database structure, described here. There are three databases, 'data' holds the readings from the controllers; 'logging' stores alarms, commands issued to controllers, logging messages, and the history of changes to the controller configurations; 'settings' stores information about emergency contacts, the settings of all controllers, and the values used in the various operating modes (logging levels, message frequency, etc). 'data' and 'logging' will be created when needed, but the 'settings' needs to be created beforehand. See [Controllers](Plugins), [Contacts](Contacts), and below for more information.

### Webapp
There is also a nice Webapp that allows for convenient remote viewing of the system. Check it out [here](https://github.com/AG-Schumann/webapp.git)

***
## Setup
Once all the requisite software is ready, the database needs to be populated with the information necessary for operation. Load config files (see [Controllers](Plugins)) with `./DobermanDB.py --add-controller <filename>`, add contacts with `./DobermanDB.py --add-contact`, and operational modes with `./DobermanDB.py --add-opmode`. You'll need to make a collection called `defaults` in the `settings` database, containing only one document. This document should have a `runmode` field (for the current runmode), an `online` field (set to `False`), and a `tty_update` field (set to a date).

***
## Operation
Doberman is run by calling `./Doberman.py [--runmode RUNMODE] [--start-all]`. If `--start-all` is specified, all not-currently-running controllers are started as daemons, otherwise Doberman just monitors the database for alarms. Interaction with the process while it's running is done via the database (DobermanDB.py). You can issue commands to the process (see [Commands](Commands) for more) and change alarm/warning levels. To stop, you can kill Doberman with ctrl-c, or issue the 'doberman stop' command. If Doberman starts the plugins, the `Longwatch.py` program might be useful as it will display any log messages (it is basically `tail -f`, but for the database).