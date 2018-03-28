Object Persistance
------------------

Only [PWMUD objects](PWMUD-Objects) are saved.

A [PWMUD object](PWMUD-Objects) is a standard Python object that extends the Core 
object and has been instantiated through using one of the object efuns such as [`create_object()`](create_object).

The Core object uses a mechanism (see below) which
allows each object to maintain a list of which of its attributes have
been changed since the last save and thus need to be saved the next
time it is the object's turn to be saved.

Objects do not decide when they get saved, the engine decides this, as
part of its core game loop.  The exact timing of when this happens, depends on a number of
factors:

- How many objects has been changed?  The engine will only save up to
  a certain number of objects per loop, so if a lot of objects are
  changed, it may take several game loops to save all objects.
  Settings exists to adjust how many objects are saved per loop.

- How much has the object been changed.  Objects with many changes are
  prioritised higher in the list and will be saved sooner than objects
  with fewer changes.

- How long has the object been in the list of pending saves?  The
  longer an object has been pending a save, the higher priority it
  will get in the save queue.

- Has the object been saved recently?  To avoid excessively writing to disk for changes that are invalidated instantly anyway, there is an embargo period after a save, during which an object won't be saved, even if it otherwise qualifies for saving.

- All objects are saved as part of a normal shutdown of the engine.

When an object is saved, the data is created in a new file associated to the object.
The idea is that only changes are saved and by creating a new file you
avoid having to rewrite a single file as most objects will only have
a few attributes changed in its life cycle.

The disadvantage with this incremental approach is that you have to run
periodic clean-ups of the save files to reduce their numbers and thus
loading times.

## Core Object

Through `__setattr__()`, the Core object flags all accesses to setting values on attributes.  This causes the `__dirty` set to have that attribute added `self.__dirty.add(attrib)`.  The attribute `__dirty_count` is also incremented by 1.  If `__dirty_count` was previously 0, then a callback is made to the engine that puts the object's name in the set of dirty objects.

Changes to the Core object attributes that govern persistence are never saved, and thus don't set the dirty flag.

When the Core object initialises, `__last_save` is set to `None`, `__dirty` is set to the empty set, and `__dirty_count` is set to `0`.

Whenever the engine saves an object, `__last_save` is set to the current epoch timestamp, `__dirty_count` is reset to 0, and `__dirty` is reset to the empty set.

## Engine interface

Each game loop, if it has been at least `persist_min_interval` seconds (float number, eg., 0.1 would be 100 milliseconds) since the last save, the engine loops over the `dirty_objects` set 


FIXME: How to deal with very large data structures?
