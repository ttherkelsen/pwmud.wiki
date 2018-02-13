A configuration object follows this EBNF:

In short:
* Configuration objects are loaded using the fun load_data()
* The file is read line by line
* Space is the the only valid whitespace character, and it is always optional to use whitespace
* All characters following a '#' character are ignored, including the '#'
* Empty lines are ignored
* Names is one or more words matching this regex: `[a-zA-Z][0-9a-zA-Z_]*` separated with the '.' characters and, optionally, whitespace
* Values are always assigned to names using the '=' operator, for example `a = 42`
* Value types can be divided into base type and compound types.  Compound types can contain both base and compound types
* Valid base types: numbers (42, -5, 3.4), strings ("foo")
* Valid compound types: lists ([ 1, 2, 3 ]), dictionaries ({ 1: 3, "foo": "bar" }
* Two (or more) string definitions only separated by whitespace and/or empty lines will be concatenated into one large string, for example `a = "for" "bar"` is the same as `a = "foobar"`
* You can create a hierarchy of configuration objects by using the '.' character in names.  For example `a.b = 42` will return a configuration object with only the name `a` in it; the value of a is then another configuration object with a single name `b` in it that has the value 42.
* Another Configuration object can be included using `:<path>:`, for example `:/conf/words:`.  The path can be relative, in which case it is relative to the current configuration file's path.  Note that the other Configuration object will be loaded and compiled on its own, but will be copied into the current Configuration object.  If the other Configuration object is changed on disk later, these changes will not be reflected in the current Configuration object.


Data objects are highly controlled (only superusers have write access) as they are read as-is and the data in them is implicitly trusted, similar to how the code in class files is implicitly trusted.  Because of this, they are just as dangerous as code.  Data objects are mostly created automatically by the engine during object state dumps, but they can be created manually by "compiling" Configuration objects.

Configuration objects follow a simple Python-like syntax and are parsed as text.  This means that restrictions on size and complexity of the resulting data can be enforced.