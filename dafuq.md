# Todo
* Name this project

# What is it tho

## The object model

* Object is an instance of an AggregateType
* AggregateType is an ordered collection of Components
* Components are a description of data, they have a table of messages that are relevant to access their data

### Components

A static component represents a type known to the system at compiletime, using Nim's metaprogramming features.   
A dynamic component has a number of slots which hold Objects.   
A component that holds no data can be called behavioral. These components can be freely added and removed from AggregateTypes.

### AggregateType

Just a list of components and data offsets. Components can be moved around freely, but adding or removing a data component would require reallocating the Objects that used them.


Message
Message is a function that operates on an entity. There are two kinds of messages, unicast and multicast. Unicast messages are fulfilled by at most ONE component, while multicast messages may be
Return value
Only unicast messages may return a value. For multicast messages, another mechanism would have to be added to make sense of all the return values. That sounds like YOU work to me, lul. I recommend you pass along a seq where results can be collected, then you can make sense of them later: