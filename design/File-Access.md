As part of its design, PWMud does not allow generic, direct file access.  From the library side of a PWMud, you cannot ask for the contents of a specific file, nor can you create files.

The only way you can bring new code (and data) into a running PWMud is by using efuns like [`create_object`](create_object) which manipulates objects, or by adding the data by using APIs inside the library (which stores the data in objects).

So how do efuns know where to look for things, whether it is class definitions or configuration objects?

When you start PWMud (FIXME: Create manual for how to start PWMud), you must specify a list of paths, called object_paths (FIXME: Create link to manual about the config module, specifically the object_paths section).  The Engine traverses this list, in order, until a matching file is found.

For example, if object_paths is

```python
object_paths = [
    "/opt/pwmud/corelib.zip",
    "/opt/pwmud/gamedata/",
]
```

And you call `create_object("/core/objects/account")`, then the Engine will first look in the `corelib.zip` zip file for a file with the path `"core/objects/account.py"`.  If no file is found, then the Engine will look for a file with the path `"/opt/pwmud/gamedata/core/objects/account.py"`.  If that can't be found, the Engine will raise a FileNotFound exception.
