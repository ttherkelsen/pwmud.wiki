Engine interface methods in the Controller object:

config(name) - return configuration data for name

init() - called by the engine to signal that it is ready.  As soon as init() returns, the engine will begin processing requests from the Internet.

allow_connect(ip, port) - if ip is not allowed to connect to port, raise ConnectionError(msg)

connect(connectionid) - called by the engine when a TCP connection has been established.  Can raise ConnectionError(msg) to abort the connection from this method.  If a connection needs to be closed later on, the efun close_connection() must be called.

disconnect(connectionid) - called by the engine when a TCP connection has been closed from the client side.

receive_message(connectionid) - called by the engine when a message has been received from the client side.

