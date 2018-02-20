This document describes the 3 scenarios in which a class may be loaded from disk.

### `load_class(pwmud_path)`

This is by far this most common scenario.  It is used to extend classes for use in PWMud.

Workflow steps:

1) If the class is not already loaded, skip to step 1) of common workflow
2) Return the latest loaded class

### `load_class(pwmud_path +"#"+ guid)`

This is used to load a specific instance of a class.  It is only used as part of the persistence machinery to ensure that when a class object is loaded after a restart of PWMud it is the same class.

1) If the class is not loaded, raise error
2) Return the class with the 

### `reload_class(pwmud_path)`

### Common workflow steps to load class from disk