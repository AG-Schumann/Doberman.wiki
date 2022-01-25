Welcome to the Doberman wiki!
# Doberman

_2022-01-25_

**This page:**
1. Overview
2. Installation

**Other pages:**
* [Database](Database)
* [Plugins](Plugins)

***
## Overview
Doberman: Detector OBservation and Error Reporting Multiadaptive ApplicatioN: a generic slow-control application for small to medium experiments. Works great for O(10)-O(100) quantities but should scale to O(1000).

### Glossary
* **device** - A physical hardware module you attach to a computer or the network that can be communicated with. This module has at least one sensor attached to it.
* **sensor** - a thing that measures a quantity, for instance a pressure gauge or load cell or PT100, etc.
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
5. Doberman assumes a certain database structure, described on [this page](Database).

### InfluxDB
1. Follow [the instructions](https://portal.influxdata.com/downloads/) to download and setup InfluxDB.
2. Set up an organization and two buckets, one will hold the "general" data and one will host data from the system monitor. We recommend an infinite retention policy for the general data and something like 30 days for the system monitor (unless you want that data kept for longer). You'll also need to set up an access token.
3. Map these two buckets and retention policy to databases following [these steps](https://docs.influxdata.com/influxdb/v2.0/query-data/influxql/#map-unmapped-buckets).

### Doberman
1. Clone the git repo: `git clone https://github.com/AG-Schumann/Doberman.git`
2. Activate the environment (if you made one): `conda activate <environment name>`
3. Install the packages: `python setup.py develop`


### Web interface
There is also a nice web application that was designed as a user front-end. Check it out [here](https://github.com/AG-Schumann/doberview2.git). We won't cover setup or use here, but the base assumption is that you're going to be using this as the interface.
