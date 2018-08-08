Welcome to the Doberman wiki!
# Doberman

_2018-07-30_

**Table of Contents:**
1. Overview
2. Installation
3. Setup
4. Operation

***
## Overview
Doberman: Detector OBservation and Error Reporting Multiadaptive ApplicatioN: a generic slow-control application for small to medium experiments.

Each sensor has a Plugin that can either operate independently or be controlled by the Doberman executable. Every plugin periodically reads data from its sensor, checks to make sure the readings are within the specified safety margins, and adds the data to a central MongoDB database. The Doberman executable checks for any alarms logged by controllers, and sends messages if something is wrong.

***
## Installation
Installation tested for Ubuntu 18.04. YMMV.
### Anaconda
1. Download and install [Anaconda with python 3.6](https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh).
2. Make yourself an environment with a fancy name (for instance, 'Doberman'), and include the 'pymongo', 'pyserial', and 'pyusb' packages: `conda create -n <env_name> pymongo pyserial pyusb`

### MongoDB
1. Follow [the instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) to install and start MongoDB. You might want to change the default port that Mongo listens on to something other than the default 27017.
2. Make users with suitable roles. You'll want a generic account with read/write access for Doberman (and its plugins), an admin role, a read-only role for the Webapp (if you plan on using it), and possibly also a godmode role.

### Doberman
1. Clone the git repo: `git clone https://github.com/AG-Schumann/Doberman.git`

Doberman assumes a certain database structure, described here. There are three databases, 'data' holds the readings from the controllers; 'logging' stores alarms, commands issued to controllers, logging messages, and the history of changes to the controller configurations; 'settings' stores information about emergency contacts, the settings of all controllers, and the values used in the various operating modes (logging levels, message frequency, etc). 'data' and 'logging' will be created when needed, but the 'settings' needs to be created beforehand. See [Controllers](Plugins), [Contacts](Contacts), and below for more information.

### Webapp
There is also a nice Webapp that allows for convenient remote viewing of the system. Check it out [here](https://github.com/AG-Schumann/webapp.git)

***
## Setup
Once all the requisite software is ready, the database needs to be populated with the information necessary for operation. Load config files (see [Controllers](Plugins)) with `./DobermanDB.py --add-controller <filename>`, add contacts with `./DobermanDB.py --add-contact`, and operational modes with `./DobermanDB.py --add-opmode`. You'll need to make a collection called `defaults` in the `settings` database, containing only one document. This document should have a `runmode` field (for the current runmode), an `online` field (set to `False`), and a `tty_update` field (set to a date).

***
## Operation
Doberman is run by calling `./Doberman.py [--runmode RUNMODE] [--start-all]`. If `--start-all` is specified, all not-currently-running controllers are started as daemons, otherwise Doberman just monitors the database for alarms. Interaction with the process while it's running is done via the database (DobermanDB.py). You can issue commands to the process (see [Commands](Commands) for more) and change alarm/warning levels. To stop, you can kill Doberman with ctrl-c, or issue the 'doberman stop' command. If Doberman starts the plugins, the `Longwatch.py` program might be useful as it will display any log messages (it is basically `tail -f`, but for the database).