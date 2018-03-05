## Synopsis

`create_object` - Create an object based on a class or data file.

## API

`create_object(path: str, name: str = None, type: str = "python") -> CoreObject`

  `path`  
  Must be a string containing a valid path (FIXME: link to doc file describing what a valid path is).

  `name`  
  Optional non-empty string, default value `None`.  See [Naming Objects](create_object#naming-objects) below.

  `type`  
  Optional string, default value `"python"`, legal values: `"python"` or `"config"`.
  See [Types of Objects](create_object#types-of-objects) below.

## Description

`create_object()` is used to create new objects and it is one of the few ways to bring new code (and data) into a running instance of PWMud.

Regardless of type chosen, the resulting object will always be an object, based on an instantiated Python class.

### Naming Objects

Per default, an object will be named `<path>#<guid>` once it is created.  So, for example, if you called

```python
create_object("/foo/bar/baz")
```

The resulting object would be named `/foo/bar/baz#521` (assuming the next guid in line was 521).

You can override this default behaviour by specifying the name you wish your object to have in the `name` parameter.  This custom name must:

1) be a non-empty string
2) not already be in use

Since default names always begin with the `"/"` character, convention says it is a good idea to let your custom object names begin with any other character, in order to clearly show that the object has a custom name.  However, `create_object()` does not enforce this.

### Types of Objects

There are two types of objects: `python` and `config`.  If not specified using the `type` parameter, `create_object()` will create a `python` object.  The rules surrounding each type of object are outlined below.

#### `python`

The `path` parameter is suffixed `".py"` and the resulting file is assumed to contain Python code, specifically, a class definition suitable to be loaded into PWMud.  Please see [PWMud Objects](PWMud-Objects) for more information.

#### `config`

The `path` parameter is suffixed `".cfg"` and the resulting file is assumed to contain a valid configuration object.  Please see [Configuration Objects](Configuration-Objects) for more information.

## Examples

```python
obj = create_object("/core/command/ls")
call_object(obj, "run", cmdline)
```
```python
obj = create_object("/core/handlers/account", name="handler:account")
call_object(obj, "get_accounts")
```

```python
obj = create_object("/game/zones/nyc/npcs/major_tom", type="config")
call_object(obj, "move_to", "/games/zones/nyc/locations/majors_office")
```

## See also

[`reload_object()`](reload_object)  
[`upgrade_object()`](upgrade_object)  
[`destroy_object()`](destroy_object)  
[`call_object()`](call_object)  