# Plugins and Controllers

## Controller code
A few base classes exist that handle everything except controller-specific things (like what commands to issue). Your class should inherit from either `ControllerBase.SerialController` or `ControllerBase.LANController` (or for special cases `ControllerBase.Controller`) depending on how your controller connects to the host machine. You need to add a small amount of code for the constructor, a routine that allows your controller to identify itself, the main routine that pulls the information you want from the controller. If you want your controller to accept specific commands, create a `command_patterns` member as described [here](Commands), and also add a class-wide member 'accepted_commands', which is a list of accepted commands and a brief description.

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

Description of fields:
* `_msg_start`: the character(s) prepended to any message delivered to the controller
* `_msg_end`: the character(s) appended to any message delivered to the controller
* `commands`: a dictionary (or possibly list) of commands that can be issued to the controller that will make the controller do something or return some useful quantity.

Controller-specific quantities are stored in the `additional_params` field in the database doc, and are automatically loaded in the parent constructor. If there are commands to be written to the controller to initialize it properly, reimplement the `_getControl` method (see the code for details).

### Example identify routine
    def isThisMe(self, dev):
        resp = self.SendRecv(self.commands['identify'], dev)
        if not resp['data'] or resp['retval']:
            return False
        if resp['data'] == self.serialID:
            return True
        return False

The `isThisMe` method is only necessary for USB controllers (those inheriting `SerialController`). The `serialID` is part of the `address` field in the config doc and is automatically loaded.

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
        return {'retcode' : status, 'data' : vals}

For info about commands, see [here](Commands)

## Controller configuration

New controllers can be added by filling a text file with the configuration settings. The format must be a python-readable dictionary:

    {
        "name" : "smartec_uti1",
        "status" : {
                "testing" : "ON",
                "default" : "ON",
                "recovery" : "ON"
        },
        "readings" : [
            {
                "description" : "slm1",
                "level" : {
                    "default" : 0,
                    "testing" : -1,
                    "recovery" : 1
                },
                "recurrence" : 3,
                "alarms" : [
                    [3,8],
                    [2,9],
                    [1,10]
                ],
            },
            ...
        ],
        "readout_interval" : 5,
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
* `name`: the name of the sensor. This determines the file the program will look for (stripping numbers at the end if necessary)
* `status`: if the sensor is used in the various operational modes
* `readings`: an array of documents (one for each distinct value the sensor records) containing:
  * `description`: a short description of this reading
  * `level`: a dictionary mapping runmodes to minimum alarm levels (-1 disables)
  * `recurrence`: how many successive readings outside the alarm range must accumulate before an alarm is raised
  * `alarms`: a list of `[low alarm value, high alarm value]` lists for each level of alarms (in order of increasing severity)
* `address`: how to connect to the device. Serial devices must have a `ttyUSB` field and should have a `serialID` field, which is some uniquely-identifying quantity. LAN controllers need `ip` and `port` fields.
* `additional_params`: any other quantities your controller will need while operating.
* `runmode`: the current runmode (determines which alarm settings are used)
* `online`: if the plugin is currently running (set to False)

Pass a file with this information in it to the DobermanDB and it will add the controller to the database.