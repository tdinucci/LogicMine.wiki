This is provides the framework for a caching layer for your application. 

LogicMine.Api.ICache is the core interface which this layer relies on.  At present there is only a basic implementation of this which while hopefully useful as a reference likely isn't what you would want to use in production.

It is envisaged that over time additional ICache implementations will emerge however for now you can simply create your own implementation which hooks into the cache you want to use, e.g. Redis, Memcache, etc.