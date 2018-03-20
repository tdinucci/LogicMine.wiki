## Mine

A mine is a logical grouping of shafts.  This grouping will typically be based on some application data type. For example, you may have one mine that contains shafts which deal with Cat objects, another that deals with Dog objects and another that handles Widgets.

![Example mine](https://github.com/tdinucci/LogicMine/blob/master/Doc/Images/Mine_Layers.JPG)

## Shaft

A shaft is a logical grouping of units of work (collectively called waypoints) which operate on a single application data type.  For example, you may have a shaft which allows you to retrieve Cat objects.  

## Waypoint

There are two types of shaft waypoint; **stations** and **terminals**.

## Terminal

Every shaft has exactly one terminal and it will typically be the waypoint that generates a response for some given request.

If we have a shaft that's designed to retrieve Cat objects then the shafts terminal may read cat data from a database and create a new Cat object from this.

## Station

A shaft may have zero or more stations and these always sit above the shafts terminal.  Requests and responses flow through these stations and they can perform work on them.

If we have a shaft that's designed to retrieve Cat objects then the shafts stations may do things like; ensure the caller is allowed to retrieve cats, check a cache for the requested object and return this if it exists, log the request, modify the object which the terminal generated, etc.

## Basket

A basket is the unit of travel within a shaft.  A request is added to a basket and this is sent down a shaft.  Once a response is generated it too is added to the basket and the basket is then sent back up the shaft.

Baskets may communicate with the shaft and even with one another.  They do this by adding notes to the basket that other parties can read and react to them when they encounter the basket.

Baskets also record details of each waypoint they visit and make it possible to log detailed tracing information if you wish.

## Layers

Shafts are obviously a vertical structure and they allow for the creation of modular processing pipelines.  This vertical structure however is specific to a single shaft, meaning, if you have 10 application data type and you provide 5 operations on each type that you would have 10 mines, which each have 5 shafts.  In other words, you would need 50 individually crafted shafts.

In certain cases you will want to have shafts which are completely dedicated to a single operation however in many other cases you will not want, nor need, the overhead associated with maintaining many completely distinct shafts.

A layer is a horizontal slice through a mine which contains a set of related waypoints.  For example, you may have one layer which provides caching facilities, another which contains a data access framework, etc. Each of these layers can be slotted into a mine and this will effectively add the waypoints from this layer into all compatible shafts.  At the same time however you retain the ability to be able to customise individual shafts as required.
