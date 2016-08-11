1. Main pwmud process started from OS (pwmud <path to mud> <path to Controller object>, eg., pwmud mymud /core/controller) 
1. Load Controller (ctrl) object
1. Get ports from ctrl.config("ports")
1. Acquire OS resources (sockets)
1. Get basedir from ctrl.config("basedir")
1. (Restore state from disk)
1. Call ctrl.init()
1. Enter async I/O loop