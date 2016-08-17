The Proxy object is a special engine object which is used in lieu of a reference to the actual object.  All efuns that return objects, actually return a Proxy object instead.  It proxies all attribute access to the actual object, so that code upgrades and persistence can be done transparently and as fool proof as possible.

The proxy object has some rules with regards to accessing the actual object:

* attributes cannot be written to
* attributes cannot be deleted
* attributes which begin with "_" cannot be read
* only callable attributes can be read

These rules should not be seen as a means of implementing security, they exist solely to prevent accidental tampering with core functionality the engine depends on -- if someone really wanted to, it is not hard to write code that can circumvent the proxy object.