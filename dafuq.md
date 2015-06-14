# Todo
* Name this project

# What is it tho

## The object model

* Object is an instance of an AggregateType
* AggregateType is an ordered collection of Components
* Components are a description of data, they have a table of messages that are relevant to access their data

### Components

A static component represents a type known to the system at compiletime, using Nim's metaprogramming features to attempt to keep this GC safe.   
A dynamic component has a number of slots which hold Objects.   
A component that holds no data can be called behavioral. These components can be freely added and removed from AggregateTypes without requiring 



what is entity
Entity is an aggregate of components. Their combined data and behaviors.
what is component
Components are data and/or behavior. We use an object type (similar to a struct) to store data, and define messages to implement behavior.
Message
Message is a function that operates on an entity. There are two kinds of messages, unicast and multicast. Unicast messages are fulfilled by at most ONE component, while multicast messages may be
Return value
Only unicast messages may return a value. For multicast messages, another mechanism would have to be added to make sense of all the return values. That sounds like YOU work to me, lul. I recommend you pass along a seq where results can be collected, then you can make sense of them later: