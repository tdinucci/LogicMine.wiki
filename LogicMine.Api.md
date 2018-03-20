## REST

The LogicMine.Api project is a framework for building API's bases on REST principles.  Put as simply as possible, you have a small number of core operations and you submit and retrieve resources using these.  This is in contrast to RPC where you have a high number of core operations.

A couple of the main issues with RPC are:

* Each time you create a new operation you're on your own.  Each operation is a new entry point into your application and if you're tired one day and forget to call into the correct security routines or don't use a cache properly (just to pick a couple of examples) you have a problem.

* Versioning RPC operations can be hard.  If you change a procedures signature then you will very likely have to modify all callers.  At best this is overhead you don't need, at worst you won't be able to modifying calling code (i.e. external systems) and these will break.

With REST, since you have a small set of entry points and you pass resources/messages this means:

* You do not create new core operations.  You have a standard set of entry points for getting, creating, updating and deleting resources.  This means requests can be automatically funnelled through the same architecture, meaning you don't have to worry about forgetting to authorise a particular call or invalidate your cache.

* You do not change core operation signatures which means it's easier to change functionality without having to alter calling code - rather than adding a parameter to some procedure you can add an optional field to your resource/message.     Better yet, you won't change existing resources/messages but you create new versions which contain the new attributes.

