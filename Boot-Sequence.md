1. Main pwmud process started from OS.
1. Read configuration file
1. Acquisition of OS resources (socket)
1. pwmud loads and validates Overrides object
1. pwmud loads and validates Controller object
1. pwmud calls Controller.init()
1. pwmud enters async I/O loop