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

## The language and the VM

I have chosen to model a Smalltalk-like language on top of the object model. A virtual machine was implemented to make this possible. The VM is a test of the object model, and my patience/sanity. Smalltalk is a language with incredibly simple requirements, there is no branching for control flow for example, blocks are used instead. This means that instead of using bytecode instructions to jump, the game becomes correctly managing an active context. The root VM is a simple object that encapsulates an active context. It provides an entry point "tick" that performs one instruction on the active context and returns.

### VM goals

* Serialization of state - at any time the VM should be able to serialize to be able to saved to disk or sent over a network
* All data, no hoodoo - primitive methods are black boxes that block execution until they return, the goal then should be to describe the VM in the object system but in high enough terms that it can describe itself. The goal is to remove the black boxes and let uncensored nudity flow freely.

### Bytecode

Bytecode always lives in methods

Currently necessary instruction set:
```nim
type Instr* {.pure.} = enum
    NOP, 
    PushPOD, PushBLOCK, 
    PushNIL, PushThisContext,
    Pop, Send, 
    GetSlot, SetSlot, ExecPrimitive, 
    Return
```