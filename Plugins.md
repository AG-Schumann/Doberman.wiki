# Plugins and Sensors

## Sensor code
A few base classes exist that handle everything except sensor-specific things (like what commands to issue). A sensor that connects via serial (COM/USB) should inherit from `SensorBase.SerialSensor`, sensors connecting via ethernet should inherit from `SensorBase.LANSensor`, sensors requiring no hardware (for instance, system monitors that only need to make shell calls) should inherit from `SensorBase.SofwareSensor`, or for special cases `SensorBase.Sensor`. You need to add a small amount of code for sensor initialization, a routine that allows your sensor to identify itself (only necessary for USB sensors), and how to extract the desired information from each reading. If you want your sensor to accept specific commands, create a `command_patterns` member as described [here](Commands), and also add a class-wide member 'accepted_commands', which is a list of accepted commands and a brief description. The `ExampleController.py` file contains a detailed explanation of how to implement required members and methods.

### Example initialization
    def SetupBeforeOpening(self):
        self._msg_start = '*'
        self._msg_end = '\r\n'
        self.commands = {
            'read0' : 'something your sensor understands',
            'read1' : 'also something your sensor understands',
            'set_cmd' : 'also something your sensor understands',
            'identify' : 'how your sensor identifies itself',
            'prepare' : 'something that prepares your sensor for operation'
        }
        self.command_patterns = [
            (re.compile('some regex here'), lambda x : self.commands['set_cmd'].format(**x.groupdict()))
        ]
        self.reading_commands = [self.commands['read'], self.commands['also_read']]
        self.read_pattern = re.compile(b'OK;(?P<value>%s)' % utils.number_regex.encode())
        self.err_pattern = re.compile(b'ERR;')
    
    def SetupAfterOpening(self):
       self.SendRecv(self.commands['prepare'])

Description of fields:
* `_msg_start`: the character(s) prepended to any message delivered to the controller
* `_msg_end`: the character(s) appended to any message delivered to the controller
* `commands`: a dictionary (or possibly list) of commands that can be issued to the controller that will make the controller do something or return some useful quantity.
* `reading_commands`: this is a required member. This is the list of commands to be issued to the sensor corresponding to each reading the sensor records.
* `read_pattern`: a regular expression that is helpful for parsing the sensor's output
* `err_pattern`: a regular expression helpful for determining if the sensor successfully read out one value

Sensor-specific quantities are stored in the `additional_params` field in the database doc, and are automatically loaded in the constructor. If there are commands to be issued to the sensor to initialize it properly, implement the SetupAfterOpening method (see the code for details).

### Example identify routine
    def isThisMe(self, dev):
        resp = self.SendRecv(self.commands['identify'], dev)
        if not resp['data'] or resp['retval']:
            return False
        if resp['data'] == self.serialID:
            return True
        return False

The `isThisMe` method is only necessary for USB controllers (those inheriting `SerialSensor` and connected to the system via USB). The `serialID` should be part of the `address` field in the config doc and will be automatically loaded.

### Example reading processing
    def ProcessOneReading(self, index, data):
        if self.error_pattern.search(data):
            return -1
        m = self.read_pattern.search(data):
        if not m:
            return -2
        return float(m.group('value'))

For info about commands, see [here](Commands)

## Sensor configuration

New sensors can be added by filling a text file with the configuration settings. The format must be json-encodable:

    {
        "name" : "smartec_uti1",
        "readings" : [
            {
                "name" : "slm1",
                "description" : "Short level meter 1",
                "readout_interval" : 15,
                "config" : 
                    {
                        "default" :
                            {
                                "level" : 0,
                                "active" : true
                            },
                        "testing" :
                            {
                                "level" : -1,
                                "active" : true
                            },
                        "recovery" :
                            {
                                "level" : 1,
                                "active" : false
                            }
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
        "address" : {
            "serialID" : "DN01NAN7",
            "tty" : "USB6"
        },
        "additional_params" : {
            "c_ref" : 181,
            "mode" : 2
        },
        "runmode" : "testing"
    }

What the fields mean:
* `name`: the name of the sensor. This determines the file the program will look for (stripping numbers at the end if necessary)
* `readings`: an array of documents (one for each distinct value the sensor records) containing:
  * `name`: an abbreviation used to specify the database collection this reading's values will be written to
  * `description`: a short description of this reading
  * `config`: a dictionary mapping runmodes to minimum alarm levels (-1 disables) and if this reading should be read out
  * `readout_interval`: the time in seconds between reads of this value.
  * `recurrence`: how many successive readings outside the alarm range must accumulate before an alarm is raised
  * `alarms`: a list of `[low alarm value, high alarm value]` lists for each level of alarms (in order of increasing severity)
* `address`: how to connect to the device. Serial devices must have a `tty` field (`S[\d]` for COM connections or `USB[\d]` for USB connections) and should have a `serialID` field, which is some uniquely-identifying quantity. LAN controllers need `ip` and `port` fields.
* `additional_params`: any other quantities your controller will need while operating.
* `runmode`: the current runmode (determines which alarm settings are used)
Pass a file with this information in it to the DobermanDB and it will add the controller to the database.