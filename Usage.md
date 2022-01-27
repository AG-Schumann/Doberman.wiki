# Usage

Doberman is built around a single executable `Monitor.py` that has multiple uses. We'll go over their uses here. The core principle behind Doberman is that you want some function called at some interval. This function probably asks a device to read out one sensor, but there are also a large variety of other possiblities. Doberman is written around this concept.

All Monitors respond quickly to `ctrl-c` and should shut down within a second. Sometimes it can take a bit longer if it's in the middle of something that can't be interrupted, but we're still talking a few seconds.

## Deployment paradigm

We initially had everything running in systemd, but this proved to be difficult in some situations, mainly in handling some error states, and in starting things remotely. After a wildly successful experiment involving `screen` and an automated software controller in the XENONnT DAQ system, we changed the operational paradigm to have everything run in screen sessions. This makes automated control much simpler. This is discussed more in the Hypervisor section below.

## Common things

All Monitors will periodically heartbeat with the database. The hypervisor periodically checks heartbeats from all running Monitors. If one isn't running that is supposed to be, it gets started. All monitors also listen for internal communications. The port numbers for this start at 8943, each device on each host gets its own port. You don't need to specify these, they will happen automatically.

### Interprocess communication

All communication routes through the dispatcher, which runs as part of the hypervisor. The dispatcher receives all messages, holds onto them for as long as is necessary, and then sends them to their destination (assuming the recipient is online). The message buffering is to support scheduling messages for some point in the future, usually this is a pipeline scheduling state changes but other uses also exist. Sending commands is done via a call to the database API (`Database.log_command`).

Each Monitor accepts different commands, so we'll cover them in their sections.

## DeviceMonitor

You'll have one of these for each device you want read out. Start using the provided helper script `./start_process.sh -d <device>` or manually with `./Monitor.py --device <device>`. The helper script will start the process in a screen. The monitor will start up, connect to its device, and begin reading out all configured sensors.

### Commands

Device monitors accept the following commands:
* `stop`: stop and shutdown
* `reload_sensors`: if you want to add or remove sensors you just cabled in, you don't need to restart the monitor. Update the database and issue this command.
* `set <quantity> <value>`: tell the device to set `<quantity>` to `<value>`, whatever those are. `<quantity>` and `<value>` are forwarded to the device driver for it to deal with. Please note that `<value>` have spaces in it but `<quantity>` can, so `set valve 3 open` is fine, but `set heater 1 max power` isn't.

## AlarmMonitor

This monitor monitors the database for unacknowledged alarms. If it finds one, it distributes it to appropriate people using specified methods. See the [alarm page](Alarms) for more details on alarm distribution. Start in a screen with `./Monitor.py --alarm`. The helper script doesn't know how to start the Alarm monitor because it shouldn't be something that needs restarting regularly.

### Commands

None

## PipelineMonitor

There are two kinds of pipeline monitors. All alarm pipelines are handled by one dedicated pipeline monitor, while all control pipelines run by themselves. The idea behind this was that the Nodes used in control pipelines usually undergo significant testing during development, and you have to restart the process to reload updated code. Alarm nodes, by comparison, tend not to get updates unless some major bug is found in which case you're restarting all of them. Once control nodes become stable then they don't need to run by themselves, but in the early stages while the code is still at least luke-warm it's a necessity. Start the alarm pipeline with `./Monitor.py --pipeline pl_alarm`, and control pipelines with either `./start_process.sh -p <name>` or `./Monitor.py --pipeline <name>`.

### Commands

Pipeline monitors take the following commands:
* `pipelinectl_start <name>`: start the specified pipeline
* `pipelinectl_stop <name>`: stop the specified pipeline
* `pipelinectl_restart <name>`: restart the specified pipeline
* `pipelinectl_silent <name>`: silence the specified pipeline
* `pipelinectl_active <name>`: activate the specified pipeline
* `stop`: stop the monitor and shut down all owned pipelines.

Note that the `pipelinectl` commands require that the specified pipeline is actually owned by the monitor handling the command (`start` obviously excluded).

## Hypervisor

If something goes wrong and one of your readout machines crashes and reboots in the small hours of the morning (this is exceedingly rare but stay with me), do you want to get woken up by an alarm or only find out when you get to the lab after coffee, or do you want something to automatically restart everything? This is the job of the hypervisor. It makes sure that everything that's supposed to be running is running. It does this via commands over ssh, so be sure to have your ssh permissions set up. This is also why `screen` is more convenient than systemd; slow control doesn't need sudo-level permissions but systemd does, and running commands as root via ssh without a password is a _staggeringly massive_ security risk. Screen doesn't have this limitation. The hypervisor keeps a list of everything that's currently running (specifically, Monitors add and remove themselves from this list on startup and shutdown), and also a list of things that are supposed to be running (the "managed" things). Things that are supposed to be running but aren't will get started. Note that the hypervisor isn't a panacea and if the problem is the readout device itself then there's not much it can do, but it is still very useful. The hypervisor also acts as the central dispatcher for interprocess communication, so while you don't need to give it devices to manage, it does still need to run. Also, the hypervisor will compress all logfiles older than one week. Start in a screen with `./Monitor.py --hypervisor`.

The obvious next question is 'quis custodiet ipsos custodes?'. Pretty much everything the hypervisor does is wrapped in `try-except` blocks so it's nearly impossible for the hypervisor itself to crash. The machine hosting it can crash, but the average server running linux should be able to put out continuous years of uptime, and if it randomly crashes on a semiregular basis then the underlying hardware is probably faulty and you should replace it.

It should go without saying that there should only be one hypervisor running at any one time.

### Commands

The hypervisor accepts the following commands:
* `start <name>`: start whatever `<name>` is. If it isn't a device it's assumed to be a pipeline. If it's neither then what are you doing?
* `manage <name>`: add `<name>` to the list of managed devices.
* `unmanage <name>`: remove `<name>` from the list of managed devices.
* `kill <name>`: whatever `<name>` is, take it out back and unceremoniously get rid of it. This forces an unclean shutdown. If `<name>` isn't a device it's assumed to be the name of a screen running on localhost.

Note that `stop` commands are issued directly to the Monitor in question, so the hypervisor doesn't need to get involved.
