## Synopsis

`create_object` - Create an object, based on a class or data file.

## API

`create_object(path: str, name: str = None, type: str = "python") -> CoreObject`

  `path`  
  Must be a string containing a valid path (FIXME: link to doc file describing what a valid path is).

  `name`  
  Optional string, default value None.  See [Naming Objects](create_object#naming-objects) below.

  `type`  
  Optional string, default value "python".  See Types of Objects below.

## Description

`create_object()` is used to create new objects and it is one of the few ways to bring new code (and data) into a running instance of PWMud.

### Naming Objects

### Types of Objects

## Examples

```python
obj = create_object("/core/command/ls")
call_object(obj, "run", cmdline)
```
```python
obj = create_object("/core/objects/account", name="@account:admin")
call_object(obj, "set_email", "quux@example.com")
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