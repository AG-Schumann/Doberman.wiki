# Commands and how Doberman deals with them

Commands have a fairly simple format:

    <who the command goes to> <what you want them to do>

For instance, the command `doberman stop` tells the Doberman executable to stop, which it will do within 30 seconds (which is how often it checks for new commands). The command `isegNHQ Vset 1000.0` tells the isegNHQ plugin to set the voltage (Vset) to 1000.0 volts. An important caveat is that each part of the program only ever really sees the second half of the command. The name ('doberman', 'isegNHQ', etc) is stored in a separate field in the database. For the controller code that parses the command, [regular expressions](https://xkcd.com/208) might be useful. Everyone checks very regularly for un-acknowledged commands, so any issued command should be acknowledged shortly after is it logged.