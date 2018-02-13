Objects in pwmud are subject to rules and restrictions that normal Python objects are not.  These rules exist primarily for two reasons:

1. Ensure that pwmud is able to perform runtime, transparent code upgrades of objects (ie., replace the class of instantiated objects, without otherwise changing the object)
1. Ensure that pwmud is able to observe and control game state for purpose of object persistence across restarts of pwmud.

The class definitions for objects are always stored on disk and have the extension ".py".  Class files always only contain one class definition, which must be named the same as the basename of the file, excluding the extension.  Example: If you have filename "/game/library/item/weapon/sword.py" then the class name in the file must be "sword".  An object created from the class will be named with the full class file's path, excluding the extension, suffixed "#<unique id>".  In this example an object name could be "/game/library/item/weapon/sword#511". 

For the purpose of extending other classes, load_class() must be used.  Continuing the example, suppose our sword class extends item, then the class statement would look like this:

    class sword(load_class("/game/library/item")):
        .... code for the class ....

The only code the class file should contain is the class definition.  No import statements, or other global variables should be added.  The global namespace (`__builtins__`) will be populated with:

* functions defined by the engine (efuns) and Overrides object (ofuns).
* py; Most of Python's builtin functions can be accessed via the py name (eg., str() becomes py.str()) -- some have been removed to avoid accidentally calling them and breaking the MUD.
* pwmud.conf; All of pwmud's configuration is exposed in a copy, this cannot be changed runtime
* pwmud.lang; Default language strings
* any names and values returned by the Controller object's builtins() method.

The class code itself is subject to the following restrictions:

* no `__init__` should be defined; after the engine has initialised the object, create() will be called.
* any object attributes that needs to be persistent, must be properties (FIXME: exactly how is TBD)
* 