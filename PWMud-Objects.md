Objects in pwmud are subject to rules and restrictions that normal Python objects are not.  These rules exist primarily for two reasons:

1. Ensure that pwmud is able to perform runtime, transparent code upgrades of objects (ie., replace the class of instantiated objects, without otherwise changing the object)
1. Ensure that pwmud is able to observe and control game state for purpose of the object persistence across restarts of pwmud.

The class definitions for objects are always stored on disk (with the exception of virtual objects, but more about those later) and have the extension ".py".  Object files always only contain one class definition, which must be named the same as the basename of the file, excluding the extension.  Example: If you have a object file "/game/library/item/weapon/sword.py" then the class name in the file must be "sword".  The object's name will be the full object file's path, excluding the extension, suffixed "#<unique id>".  In this example an object name could be "/game/library/item/weapon/sword#511". 

For the purpose of extending other classes, load_class() must be used.  Continuing the example, suppose our sword object extends item, then the class statement would look like this:

    class sword(load_class("/game/library/item")):
        .... code for the class ....

Finally, the only code the object file should contain is the class definition.  No import statements, or other global variables should be added.