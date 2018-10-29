PID feedback control was implemented in [PR #39](https://github.com/ag-schumann/doberman/pulls/39), transforming Doberman from merely slow monitoring software into actual slow control software.

Controllers that wish to use the feedback loop must implement a FeedbackReadout method, which measures only the process variable and returns `[timestamp, value, status]`. Also, the config document must have a `feedback` field, with the following form:

    "feedback" : {
        "status" : "ON",  # or "OFF"
        "gains" : [Kp, Ti, Td],  # 0 disables a given entry (Kp==0 disables all of it), Ti and Td are in seconds
        "frequency" : float,  # seconds to wait between calls to FeedbackReadout()
        "setpoint" : float
    }

The backend is a straightforward implementation of a [PID controller](https://en.wikipedia.org/wiki/PID_controller). An internal buffer holds the history of the process variable (up to what is needed by Ti). Changes made to the parameters are reflected the next time the config doc is loaded (at the top of the main readout loop).