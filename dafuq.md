# Todo
* Name this project. Possible names:
  * [Frosted Tips](http://todayhairstyle.com/wp-content/uploads/2014/12/Frosted-tips-hairstyles15.jpg)
  * _something not derogatory_

# What is it tho

## The object model

* Object is an instance of an AggregateType
* AggregateType is an ordered collection of Components
* Components are a description of data, they have a table of messages that are relevant to access their data
* A message is a shared object owned by a Component. The base object model does not define what a message is, you could define it as a function pointer just for Nim interoperability (see PrimitiveMessage in vm.nim)

### Components

A static component represents a type known to the system at compiletime, using Nim's metaprogramming features.   
A dynamic component has a number of slots which hold Objects.   
A component that holds no data can be called behavioral. These components can be freely added and removed from AggregateTypes.

### AggregateType

Just a list of components and data offsets. Components can be moved around freely, but adding or removing a data component would require reallocating the Objects that used them. The AggregateType has a data size that is the sum of its member Components data requirements.

### Object

An Object is an instantiated AggregateType, the objects data size is the sum of its Components data requirements. 

#### Messages

Message is not defined at all in the base object model, since they are just Objects that can be made of primitive Components, you can define a message to be some function pointer type to encapsulate behavior.

##### Dispatch

Though messages are vaguely defined at this level, the method of message resolution is clear to see. If an AggregateType is an ordered collection of Components, then root behavior starts at one end and new behavior starts at the other end. Dispatching starts at the new behavior and looks back towards the root of the object to find a matching message name.