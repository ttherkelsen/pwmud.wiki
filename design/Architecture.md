PWMud is heavily inspired by the LPC tradition of mud drivers (lpmud, mudos, dgd, etc).  Think of pwmud as an onion, with each layer adding more and more abstracted behaviour.

The innermost layer is the Engine.  Its job is to interface with the OS (accepting inbound TCP connections, writing object state dumps to disk, loading class definitions from disk, instantiating objects, etc).  The Engine offers a controlled environment in which to host your MUD's data (in the form of objects), by providing a set of engine functions (efuns) which allows the objects to interact with the Engine in a safe manner.  However, this being Python, safety is largely a matter of convention.  Read the chapter on security for more information.  

Next layer is the Core library.  The Core library is a set of objects which implement various fundamental behaviour (such as account administration, editing files, interacting with other users, etc) which is not related to any specific type of game.

The Controller object is a part of the Core library.  This is a special object which acts as an arbiter between the objects in pwmud and the Engine.  It is technically possible to create a MUD which only uses the Engine and the Controller object, but this is strongly discouraged.  The Controller object provides abstraction from implementation details to the Engine, allowing the Engine to be a generic as possible.  This means that writing a Controller object from scratch can be a complex undertaking.

Wrapped over the Core library, is the Game library.  This collection of objects implement game related behaviour.  In a MUD this typically means things like Items, Swords, logic to handle combat between players and monsters, etc.

Finally, the outermost layer is the Data library.  The data library defines variants of objects solely by defining data; this layer contains no Python code, whereas all other layers do.

All of the above describe the backend of a PWMud.  The frontend is implemented in Javascript and is described elsewhere.