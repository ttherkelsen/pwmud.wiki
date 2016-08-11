Engine interface methods in the Controller object:

config(name) - return configuration data for name

init() - called by the engine to signal that it is ready.  As soon as init() returns, the engine will begin processing requests from the Internet.

allow_connect(ip, port)
connect(connectionid)
receive_message(connectionid)