The Proxy object is a special engine object which is used in lieu of a reference to the actual object.  It proxies all attribute access to the actual object, so that code upgrades and persistence can be done transparently and as fool proof as possible.

The proxy object has some rules with regards to accessing the actual object:

* attributes which begin with "_" cannot be proxied
* callable attributes can only be read, never written to
* attributes can never be deleted

These rules should not be seen as a means of implementing security -- they exist solely to facilitate engine features.