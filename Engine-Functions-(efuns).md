This is a list of the efuns which are currently exposed to all objects by being injected into `__builtins__`.  Note that all paths are relative to the root path defined when starting pwmud.  Also, the Controller object can define overrides for these functions.

load_class(path) - load the class specified by path and return it.  Used in class definitions to subclass another class (or classes).  Note that load_class() will not reload a class if it is already in memory.  See the chapter on code upgrade for more information.

send_message(connectionid, message) - used to send a message to the client connected at connectionid.

load_object(path) - load the object specified by path and return it.  If the object is already loaded, this function does not load it again.  The object id will be path + "%" + GUID, eg., "/daemon/chat%714".  See reload_object() and upgrade_object().

find_object(oid) - attempt to find the object specified by the oid (object id) and return it.  Raises ObjectNotFoundError if no object could be found.

clone_object(path) - create a new copy of the object specified by path and return it.  The object id will be path + "#" + GUID, eg., "/game/object/item/weapon/sword#82".

call_delay(object, method, delay, *args, **kwargs) - call method in object after delay milliseconds, passing along any *args and **kwargs specified to the method. A delay of 0 will cause the method to be called as soon as the current execution thread finishes and any engine housekeeping tasks are done.  Delayed calls created in the same execution thread with the same delay, are not guaranteed to be called in the order they were added.

this_connection() - returns the connectionid of the connection that started the current execution thread.  If the current thread originated from the engine (eg., call_delay() or user disconect), this_connection() will return None.

