As part of its design, PWMud does not allow generic, direct file access.  That is, from the library side of a PWMud, you cannot ask for the contents of a specific file.

The only way you can bring new code (and data) into a running PWMud is by using the efun `create_object(object_name: str, singleton: bool = False) -> PWMudObject`.