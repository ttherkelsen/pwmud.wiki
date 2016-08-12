This is a list of the efuns which are currently exposed to all objects.  Note that all paths are relative to the root path defined when starting pwmud.

load_class(path) - load the class specified by path and return it.  Used in class definitions to subclass another class (or classes).  Note that load_class() will not load a class if it is already in memory.  See the chapter on code upgrade for more information.

send_message(connectionid, message) - used to send a message to the client connected at connectionid.

load_object(path) - load the object specified by path (this will cause a load_class on the same path implicitly, if the class is not already loaded) and return it.

call_delay()

this_connection() - returns the connectionid of the connection that started the current execution thread.  If the current