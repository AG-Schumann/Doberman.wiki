# Commands and how Doberman deals with them

Commands have a fairly simple format:

    <who the command goes to> <what you want them to do>

For instance, the command `doberman stop` tells the Doberman executable to stop. The command `isegNHQ Vset 1000.0` tells the isegNHQ plugin to set the voltage (Vset) to 1000.0 volts. An important caveat is that each part of the program only ever really sees the second half of the command. The name ('doberman', 'isegNHQ', etc) is stored in a separate field in the database. For the controller code that parses the command, [regular expressions](https://xkcd.com/208) should be used (see [this](https://github.com/AG-Schumann/Doberman/pull/20) PR). Everyone checks very regularly for un-acknowledged commands logged in the past, so any issued command should be handled shortly after is it logged. Superusers can log commands directly with the database to be issued at some point in the future (not possible via the CLI).

## Adding commands to controllers

To allow a controller to accept a new command, it must be added to the `command_patterns` member in the controller's constructor. This member is a list, and each item in that list is a tuple of `(re.compile(), func)` objects. The first item is a compiled regular expression to match the desired command, and the second is a function that accepts the corresponding match object and returns the command string to be issued to the controller (which is then passed to SendRecv). Continuing the above example with the isegNHQ, a possible regex is `Vset (?P<value>-?[0-9]+(?:\.[0-9]+)?)`, and the function is `lambda x : self.setcommand.format(cmd=self.commands['Vset'], value=x.group('value'))`. If you do not know regular expressions, try [here](https://regular-expressions.info). If a lambda function is not sufficient, a class method can also be used, as long as it takes a match object as an argument.

Also, add a class-wide member `accepted_commands`, so the `help` command will do something. This should be a list of strings, listing all commands and a brief description thereof.

## Accepted commands

_Correct as of 2018-08-14_
### Doberman
Format `doberman <command>`
* `stop` : stops Doberman
* `restart` : reloads all controllers
* `runmode <runmode>` : changes Doberman's runmode
### Plugins
These commands are accepted by all plugins. Format `<plugin name> <command>`. Using `all` for the plugin name issues the command to all currently running controllers.
* `stop` : stops the plugin
* `runmode <runmode>` : changes the runmode for this plugin
* `start` : sets current status to 'ON'
* `sleep` : sets the current status to 'OFF'
* `restart` : restarts the controller (within 30 seconds)
* `help` : lists all commands accepted by the specified controller
### cryocon_22c
* `setpoint <channel> <value>` : sets the temperature setpoint for the given channel
* `loop stop` : shuts down both feedback loops
### isegNHQ
* `Vset <value>` : sets the voltage setpoint for the active channel
* `Itrip <value>` : sets the current trip threshold
* `Vramp <value>` : sets the voltage ramp rate
### MKS_MFC
* `setpoint <value>` : sets the flow setpoint
* `value <auto|close|purge>` : sets the valve mode
### Teledyne
* `setpoint <value>` : sets the flow setpoint
* `valve <auto|open|closed>` : sets the valve mode

Any controller not listed does not accept controller-specific commands