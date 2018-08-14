# Plugins and Controllers

## Controller code
A few base classes exist that handle everything except controller-specific things (like what commands to issue). Your class should inherit from either `ControllerBase.SerialController` or `ControllerBase.LANController` (or for special cases `ControllerBase.Controller`). You need to add a small amount of code for the constructor, a routine that allows your controller to identify itself, the main routine that pulls the information you want from the controller. If you want your controller to accept specific commands, create a `command_patterns` member as described [here](Commands), and also add a class-wide member 'accepted_commands', which is a list of accepted commands and a brief description.

### Example constructor
    def __init__(self, opts):
        self._msg_start = '*'
        self._msg_end = '\r\n'
        self.commands = {
            'read0' : 'something your controller understands',
            'read1' : 'also something your controller understands',
            'set_cmd' : 'also something your controller understands',
            'identify' : 'how your controller identifies itself'
        }
        super().__init__(self, opts)
        self.command_patterns = [
            (re.compile('some regex here'), lambda x : self.commands['set_cmd'].format(**x.groupdict()))
        ]

Controller-specific quantities are stored in the `additional_params` field in the database doc, and are automatically loaded in the parent constructor. If there are commands to be written to the controller to initialize it properly, reimplement the `_getControl` method (see the code for details).

### Example identify routine
    def isThisMe(self, dev):
        resp = self.SendRecv(self.commands['identify'], dev)
        if not resp['data'] or resp['retval']:
            return False
        if resp['data'] == self.serialID:
            return True
        return False

The `isThisMe` method is only necessary for USB controllers (those inheriting `SerialController`). The `serialID` is part of the `address` field in the config doc and is automatically loaded. For others the return value of this function is ignored, so it can be either `True` or `False` (as long as the function is implemented).

### Example Readout routine
    def Readout(self):
        vals = []
        status = []
        for command in ['read0', 'read1']:
            resp = self.SendRecv(command)
            status.append(resp['retval'])
            if status[-1]:
                vals.append(0)
            else:
                vals.append(float(resp['data'])
        return {'retval' : status, 'data' : vals}

For info about commands, see [here](Commands)

## Controller configuration

New controllers can be added by filling a text file with the configuration settings. The format must be a python-readable dictionary:

    {
        "name" : "smartec_uti1",
        "status" : {
                "testing" : "ON",
                "default" : "ON"
        },
        "alarm_status" : {
                "testing" : [
                        "OFF",
                        "OFF",
                        "OFF"
                ],
                "default" : [
                        "ON",
                        "ON",
                        "ON"
                ]
        },
        "warning_low" : {
                "testing" : [
                        0,
                        0,
                        0
                ],
                "default" : [
                        0,
                        0,
                        0
                ]
        },
        "warning_high" : {
                "testing" : [
                        0,
                        0,
                        0
                ],
                "default" : [
                        0,
                        0,
                        0
                ]
        },
        "alarm_low" : {
                "testing" : [
                        0,
                        0,
                        0
                ],
                "default" : [
                        0,
                        0,
                        0
                ]
        },
        "alarm_high" : {
                "testing" : [
                        0,
                        0,
                        0
                ],
                "default" : [
                        0,
                        0,
                        0
                ]
        },
        "readout_interval" : 5,
        "alarm_recurrence" : {
                "testing" : [
                        3,
                        3,
                        3
                ],
                "default" : [
                        3,
                        3,
                        3
                ]
        },
        "description" : [
            "SLM1",
            "SLM2",
            "SLM3"
        ],
        "number_of_data" : 3,
        "address" : {
            "serialID" : "DN01NAN7",
            "ttyUSB" : 6
        },
        "additional_params" : {
            "c_ref" : 181,
            "mode" : 2
        },
        "runmode" : "testing",
        "online" : False
    }

What the fields mean:
* `name`: the name of the sensor. This determines the name of the file the program will look for (stripping any numbers at the end, unless it is necessary)
* `status`: if the sensor is used in the various operational modes
* `alarm_status`: if the sensor is allows to issue alarms for its reading (for each operational mode)
* `(warning)|(alarm)_(low)|(high)`: warning and alarm levels for each operational mode
* `readout_interval`: how often (in seconds) the controller is asked for readings
* `alarm_recurrence`: how often (in minutes) the controller is allowed to log alarms (for each operational mode)
* `description`: a short description of what each value read is
* `number_of_data`: how many values you read from the controller in each read cycle
* `address`: how to connect to the device. Serial devices must have a `ttyUSB` field and should have a `serialID` field, which is some uniquely-identifying quantity. LAN controllers need `ip` and `port` fields.
* `additional_params`: any other quantities your controller will need while operating.
* `runmode`: the current runmode (determines which alarm settings are used)
* `online`: if the plugin is currently running

Pass a file with this information in it to the DobermanDB and it will add the controller to the database.