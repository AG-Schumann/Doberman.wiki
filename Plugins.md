# Plugins and devices

A few base classes exist that handle everything except device-specific things (like what commands to issue).
A device that connects via serial (COM/USB) should inherit from `Doberman.SerialDevice`, sensors connecting via ethernet should inherit from `Doberman.LANDevice`, sensors requiring no hardware (for instance, system monitors that only need to make shell calls) should inherit from `Doberman.SoftwareDevice`, or for special cases `Doberman.Device`.
One caveat on ethernet-connected devices: the `LANDevice` class assumes that a connection is established once and reused.
If you're communicating with something that assumes that sockets are cheap, disposable, and one-use-only, inherit from the `TestDevice` class (or whatever we renamed it to without updating the docs).
You need to add a small amount of code for device initialization and how to extract the desired information from the data the device returns.
If you want your device to accept specific inter-process commands, implement a `process_command` member that accepts a string.
Let's look at one example here

## Example code
    from Doberman import LANDevice, utils
    import re
    
    class SomeDeviceName(LANDevice):
Here we'll inherit from `LANDevice` because this connects via ethernet.

        def set_parameters(self):
            self._msg_end = ';\n'
            self._msg_start = '*'
            self.value_pattern = re.compile(f'(?P<value>{utils.number_regex})'.encode())
This function sets parameters that are necessary for operation and is called before any attempt is made to connect to the device. All of these are optional if not needed by your device.
* `_msg_start`: the character(s) prepended to any message delivered to the device
* `_msg_end`: the character(s) appended to any message delivered to the device
* `value_pattern`: a compiled regex with a named `value` group. Data read by the device will be scanned for this pattern, and the `value` group will be passed on. `utils.number_regex` is a regex pattern that will match any integer or floating-point number.

        def setup(self):
            self.send_recv('stop')
This function, if implemented, is called just after establishing a connection to the device.
Useful if, for instance, the device automatically sends data continuously, and you want it to stop.
`send_recv` is the function responsible for direct communication with the device, and we're telling it to send `stop` to the device.
The device itself will receive `self._msg_start + 'stop' + self._msg_end`, and we assume it knows what this means.

        def process_one_value(self, name, data):
            return float(data)
If you don't specify a `value_pattern` above, you should implement this function.
The two arguments are `name`, which is the name of a sensor, and `data`, which is a raw `bytes` string the device returned that should contain the number we're interested in.
This function is responsible for unpacking the binary and returning a float (or int, if appropriate).
In this case we just float-cast the data but you can do whatever operations you want here.

        def execute_command(self, quantity, value):
            if quantity == 'setpoint':
                return f'setpt:{value}'
This function should be implemented if your device has remotely-specifiable parameters that might need changing during operation, for instance a setpoint or a manually-controlled heater or something.
The input command will have format `set <quantity> <value>`, eg `set setpoint 177.6` and this will be separated that into `quantity` and `value` parts that this function will receive.
The return should be a string that will be issued to the device.
A return value of `None` indicates that the command was not understood, and no action will be taken.

### Where to put the driver

We recommend a git repo containing all your drivers.
We made the decision to version-control these separately from the Doberman core for maintainability reasons.
You'll need to deploy this repo somewhere, and specify the path in the host configuration (see the "host" section in the [database page](Database#hosts).

## Database entry

You need to make an entry in the database so Doberman knows what's what. The entry should look like this:

    {
        "name" : "SomeDeviceName1",
        "address" : {
            "ip" : "192.168.2.44",
            "port" : 2885
        },
        "additional_params" : {
            "c_ref" : 181,
            "mode" : 2
        },
        "status": "offline",
        "host": "slow_control_slave1",
        "commands": [
            {
                "example": "set setpoint 177.6",
                "pattern": "set setpoint [value]"
            }
        ],
        "sensors": [
            "T_LAB_01",
            "T_LAB_02",
            "W_LAB_01"
        ],
    }

What the fields mean:
* `name`: the name of the sensor. This determines the file and class the program will look for (stripping numbers at the end if necessary)
* `address`: how to connect to the device. LAN controllers need `ip` and `port` fields. Serial devices must have a `tty` field (`S[\d]` for COM connections or `USB[\d]` for USB connections) and also a `baud`. If you specify a full path as the tty (eg `/dev/my_dev_here`) it'll use that, otherwise it assumes it's of the form `/dev/tty{tty}`.
* `additional_params`: any other quantities your controller will need while operating. These quantities are set as class attributes before `self.set_parameters` is called (eg, `self.c_ref`).
* `status`: either `online` or `offline`, this field is the status of the device readout.
* `host`: the hostname of whichever machine is responsible for this device.
* `commands`: a list of dictionaries detailing commands this device accepts. Used mainly for user benefit, the device driver doesn't know about these.
* `sensors`: a list of all the sensors this device reads. Each should be the name of a sensor (with a corresponding entry in the [database](Database)). If you plan on adding sensors from the website, leave this as an empty list.
Doberman will add a few extra fields it needs for operation, but the above are the things you need to specify.

### How Doberman finds your driver

If you tell Doberman to start `SomeDeviceName1`, it'll start in the directory you specified in the host's database entry.
First it will look for `SomeDeviceName1.py`.
If this doesn't exist, it will try `SomeDeviceName.py`.
If _this_ doesn't exist, an error message is logged and the program terminates.
Inside the file, the process essentially repeats.
A class called `SomeDeviceName1` is requested; if it doesn't exist then the `1` is stripped and the process repeated.
If the named class is found then all is well, otherwise the program terminates.
