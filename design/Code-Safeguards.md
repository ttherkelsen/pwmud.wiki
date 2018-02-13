Safeguards currently implemented:

* Infinite loops will be broken with thread.interrupt_main() (ie., will raise KeyboardInterrupt in the main thread).  This is the only cross-platform way of doing it.  It is not perfect, but it does guard against accidentally locking up PWMud with an infinite or very long-running pure-python loop.

Safeguards not currently implemented:

* Code can use infinite memory (this snippet - a = []; while True: a.append(" "*(2**16)) - will very quickly consume all available memory and most likely break PWMud)
* Code that calls the underlying C implementation are uninterruptable (with thread.interrupt_main()) while in "C mode".  Any type of blocking I/O call will lock up PWMud.
* Code can use Python's introspection features to gain access to the internal datastructures of the Engine and break PWMud.
