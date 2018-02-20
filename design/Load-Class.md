This document describes the 3 scenarios in which a class may be loaded from disk.

### `load_class(name)`

This is by far this most common scenario.  It is used to extend classes for use in PWMud.

Workflow steps:

1) If the class is not already loaded, skip to step 1) of common workflow
2) Return the latest loaded class

### `load_class(name +"#"+ guid)`

This is used to load a specific instance of a class.  It is only used as part of the persistence machinery to ensure that when a class object is loaded after a restart of PWMud it is the same class.

1) If the class is not loaded, raise error
2) Return the class with the guid specified

### `reload_class(name)`

Without this function, there would be no way to load a new version of a class if it has been changed on disk.

1) If class is not loaded, skip to step 1) of common workflow
2) Compare timestamp then sha256 digest of file from disk (or database, etc) with timestamp and digest stored for newest version of loaded class.
3) If either timestamp or sha256 is different, skip to step 1) of common workflow
4) Return previously loaded class

### Common workflow steps to load class from disk

The phrase "will cause early exit" means terminating the workflow by raising an exception.

1) Get source code and file timestamp for class from file adapter.   Any file adapter errors (illegal file name, file not found, etc) are not caught and will cause early exit.
2) Compile code.  Syntax errors will cause early exit.
3) Run code.  Runtime errors will cause early exit.
4) Examine code.  There must be a class with the basename of the file (eg., if file name is "/foo/bar/baz" then class must be named "baz") and this class must be a subclass of the Core class.  Failure to meet these requirements will cause early exit.
5) Save sha256 digest of source code before it is modified
5) Modify source code so that any load_class("xxx") in the class definition are altered to load_class("xxx#guid") based on which classes the current class directly extends.  This is needed to ensure that when the class is loaded again after a restart of PWMud, that the exactly same class is constructed.
6) Update class dependency tree.  The classes the current class directly extends will have the current class added to their dependency lists.
7) Add class to class list as "\<name>#\<new guid>" = (class object, source code, file timestamp, sha256 digest, empty class dependency list)
7) Update class list "\<name>" = "\<name>#\<new guid>" so that we always have a pointer to the newest version of the class.
8) Return class object