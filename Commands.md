# Commands and how Doberman deals with them

Commands have a fairly simple format:

    <who the command goes to> <what you want them to do>

For instance, the command `doberman stop` tells the Doberman executable to stop, which it will do within 30 seconds (which is how often it checks for new commands). The command `isegNHQ Vset 1000.0` tells the isegNHQ plugin to set the voltage (Vset) to 1000.0 volts. An important caveat is that each part of the program only ever really sees the second half of the command. The name ('doberman', 'isegNHQ', etc) is stored in a separate field in the database. For the controller code that parses the command, [regular expressions](https://xkcd.com/208) might be useful. Everyone checks very regularly for un-acknowledged commands, so any issued command should be acknowledged shortly after is it logged.

## Accepted commands

_Correct as of 2018-07-31_
### Doberman
* `stop` : stops Doberman
* `restart` : reloads all controllers
* `runmode <runmode>` : changes the global runmode
### Plugins
These commands are accepted by all plugins
* `stop` : stops the plugin (this won't really be accepted unless you are running in standalone mode as Doberman will immediately try to restart the plugin)
* `runmode <runmode>` : changes the runmode for this plugin
### cryocon_22c
* `setpoint <channel> <value>` : sets the temperature setpoint for the given channel
* `loop stop` : shuts down both feedback loops
### isegNHQ
* `Vset <value>` : sets the voltage setpoint for the active channel
* `Itrip <value>` : sets the current trip threshold
* `Vramp <value>` : sets the voltage ramp rate
### iseries
None
### labjack
None
### MKS_MFC
* `setpoint <value>` : sets the flow setpoint
* `value <auto|close|purge>` : sets the valve mode
### RAD7
None
### smartec_uti
None
### Teledyne
* `setpoint <value>` : sets the flow setpoint
* `setpoint <auto|open|closed>` : sets the valve mode