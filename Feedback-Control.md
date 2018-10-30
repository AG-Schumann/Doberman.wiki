PID feedback control was implemented in [PR #39](https://github.com/ag-schumann/doberman/pull/39), transforming Doberman from merely slow monitoring software into actual slow control software.

Controllers that wish to use the feedback loop must implement the `FeedbackReadout` method, which measures only the process variable and returns `[timestamp, value, status]`. Also, the config document must have a `feedback` field, with the following form:

    "feedback" : {
        "status" : "ON",  # or "OFF"
        "gains" : [Kp, Ti, Td],  # 0 disables a given entry (Kp==0 disables all of it), Ti and Td are in seconds
        "data_index" : int,  # which index in the controller's main data readout is the one being controlled (necessary if we need to pull from the database to fill the buffer)
        "n_filter" : int,  # buffer length above which to low-pass filter the buffer (0 disables filter)
        "filter_percentiles" : [low, high],  # percentiles [0-100] of the buffer for the filter to keep
        "frequency" : float,  # seconds to wait between calls to FeedbackReadout()
        "setpoint" : float,
        "controller" : str,  # name of the controller that is controlled
        "command" : str,  # the command to be issued to 'controller'. Must accept .format(value=<float>)
    }

The backend is a straightforward implementation of a [PID controller](https://en.wikipedia.org/wiki/PID_controller). An internal buffer holds the history of the process variable (up to what is needed by `Ti`. The database is consulted if the buffer doesn't store enough). Changes made to the parameters are reflected the next time the config doc is loaded (at the top of the main readout loop).

A few additional comments:
* The controller gaining the `feedback` field and implementing the `FeedbackReadout` method must be the controller providing the process variable.
* A blind plugin is also provided to support output-only plugins (for instance a heater) that receive the control variable returned from the process controller. These plugins do not record or store data. Controllers wishing to run blind should have a `blind` field in their config doc (the value of the field is ignored)