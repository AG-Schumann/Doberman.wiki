# The Big Picture

Or, a commentary on the history and current principles underpinning Doberman.
This page will be most useful if you're looking to do serious development or just want to know why things are they way they are.

## In the beginning

When I (Darryl) took over Doberman development in mid-2018, it was a shambles.
The code base was 19k lines of copy-paste with some truly bodged solutions to certain problems that didn't actually work.
Each device driver was four files and several thousand lines.

This was clearly total chaos.
The first two major changes were to introduce a class-based heirarchy to reduce the copy-pasta, and to change the database back-end from postgreSQL to MongoDB.
There isn't anything intrinsically wrong with SQL but it does complicate a lot of the configurational stuff because you're required to have a strictly fixed formatting.

Following this, structural changes continued as new features were added that covered more or less all aspects of the program operation.

## Doberman V

By the end of the Doberman v2-4 era, we'd reached the end of what the current paradigm could offer.
All sensors (called "readings" back then) were read out at the same time, so it wasn't possible to have different readout frequencies.
We stored all the data in the MongoDB (both config data and the actual numbers we read), but using a schema that was either inefficient from the standpoint of disk usage or inefficient from the standpoint of query speed (there were some schema changes in the middle).
A re-imagining was in order.

That new idea became Doberman V.
Up to this point I had been answering the question "how do I make this software do [some task]".
I took a step back and asked a different question.
"What is a slow control program supposed to do?"
This will naturally yield a revolution rather than an evolution.
Slow control is fundamentally about doing one thing: every so often, do a thing that probably isn't that hard or complicated.
"Every so often" is probably milliseconds at the top end, and the thing can be something like "read a value from this piece of hardware", or "is the value that was just read good, or should we raise an alarm?" or "let's tell the database that we're still running properly".
It's calling simple functions on timers.
Slow control doesn't call these functions at high rates so you can get away with a lot of inefficiences.
Doberman isn't designed for massive systems with thousands of sensors (it could, though, with only minor changes. The limit is the database because everything else can be distributed).

Obviously, you need something to manage all these periodic functions.
This something is the `Monitor` base class.
It has the infrastructure to create and manage the threads that represent each function, it does the inter-process communication.
Most of the time these threads are asleep, only waking up to call their function.

This has a few subclasses.
The lowest on the totem pole is the DeviceMonitor.
This subclass owns the connection to a piece of hardware.
Each sensor is its own thread that periodically wakes up and asks the device for a number.
A relatively simple scheduler serializes the access to the hardware while still leaving all the data processing to the parallel threads.
Each thread checked to see if it should raise an alarm, and then pushed the number into InfluxDB, which we introduced to as the storage back-end.
InfluxDB is a time-series database, which is pretty much exactly what we need for storing slow control data.
We did start with what is the least efficient schema possible, but that's another thing.
Also technically we pushed first into a Kafka queue, but I'll get to that soon.

The next subclass was the HostMonitor.
This runs on one per host, and owns all the relevant DeviceMonitors.
If one of them stops responding for whatever reason, it gets killed and restarted.

Next is the AlarmMonitor.
This runs one per system, and its job is to watch for alarms created by DeviceMonitors and to send them out.

Doberman V also included a major new feature based around processing pipelines built in Apache Storm.
This was Jaron's Master's project and was inspired by some ideas presented by a colleague from Zurich.
These promised to add the "control" part of "slow control", because while I had experimented with implementing a PID controller, it wasn't pretty and suffered from major structural problems that limited its effectiveness.
Greyhound, as this pipeline system got called, promised a variety of things.
We could batch entries before putting them into Influx to optimize inserts, we could aggregate alarms together to potentially suppress messages if the system appeared to be self-correcting, basically anything we wanted.
The catch was that Storm uses Java, while everything else in the system is python.
Also the configuration wasn't straight-forward.
Storm is really intended for high-throughput processing across an entire cluster, not kilobytes per second on one machine.
Still, as a proof of concept, it was very successful.

## Doberman 6

Work on Doberman 6 began as I transitioned back into this project after work on the XENONnT DAQ started winding down in late 2021.
New ideas for the organziation and control of distributed readout systems had to be developed, tested, and deployed for XENONnT, and so it was very natural to incorporate many of these into Doberman.
There were two major changes worth discussing.

### Hypervisor

The hypervisor began its life as an idea about a highly sophisticated automated software controller that could restart processes when they stopped responding properly.
The first version for XENONnT was written and released on Christmas Eve 2020.
I was on holiday at the time, so it was the most minimum viable product possible.
Over the next year or so it was rewritten a few times and worked with such phenomenal efficacy that it very quickly became well-known as "that thing that means you won't get woken up at 2am" by people both in- and outside the DAQ group.

Needless to say, I wanted one of these for Doberman.
This meant a few things in Doberman had to change to support it.
There is very large overlap in functionality between the Host monitor and the hypervisor, so it doesn't make sense to have both.
We kicked the Host monitor to the curb.
Better to have only one thing with supervisory control over the system, than a bunch.
The hypervisor has to be able to work remotely and asynchronously via ssh, so you can't run everything as services under systemd because root via ssh is something of a security hazard.
In XENONnT everything ran in `screen`s, so this became the new rule.
It has the added advantage that you can just connect to the screen and see exactly what things are doing at any one point, rather than sifting through journald entries.
Also, you can just kill screens easily if things don't respond correctly to ctrl-c.
This isn't as easy with systemd.

A number of differences are necessary between the XENONnT DAQ hypervisor and the Doberman hypervisor.
For one, the XENONnT DAQ is more or less a fixed set of entities that are expected to always be running.
This list never changes.
For slow control, this isn't guaranteed to be the case.
Between runs you'll often stop things to do maintenance on the detector, or add new things, or whatever.
The hypervisor has to be able to differentiate between "things that are on right now" and "things that are supposed to be on right now", and you have to be able to move things between sets.
Ideally you don't want to restart it when these lists change.
Also, the hypervisor acts as the central dispatcher for interprocess communication, so it has to know about everything and how to talk to it.
Previously everything ran through the database, and Monitors would ping the database once per second to see if there was anything new.
This works but it's inefficient and doesn't really give snappy responsiveness, and it's also of questionable efficacy for a PID controller, where you may not want that kind of slop in the output.

### Pipeline

We needed something with the functionality of Greyhound.
That was very clear.
Greyhound, though, was hard to work with and relatively poorly integrated with the rest of the system.
People had started writing their own scripts to do things like automatically open or close valves based on some condition, and running these scripts on the readout hardware.
This was untenable.
The core of the Device readout is a queue to serialize access to the underlying hardware, because as a rule you can't have two things hitting the same hardware at once.
This leads to collisions, race conditions, undefined behavior, general chaos, and untraceable crashes.
So I wrote a dedicated processing pipeline specifically for Doberman.
It's a directed graph based around Node classes.
Node subclass into various things to specialize their behavior.
I don't think the code is complicated per se, it's just checking boxes.
There's a dedicated page to Pipelines on this wiki, so read that for how things work.
This provided the framework needed correlate values from different sensors, for instance if you have a load cell with a gas bottle hanging from it, and this bottle sometimes gets submerged in nitrogen, you can correct the reading of the load cell based on the expected buoyant force calculated from a level meter.

Alarm generation also got moved into Pipelines for the same reason.
It's much easier to generate alarms based on correlations between different values.
The bits of Doberman that actually do the readout don't know about each other, so they can't communicate about "ok this looks bad, but you are fine, so no cause for alarm".
I'm pretty happy with how it turned out.
It isn't optimized for speed, but it doesn't need to be.
It's purpose-built and optimized for slow control.

