## What are Service Layers?

Martin Fowler [P of EAA describes Service Layers](https://martinfowler.com/eaaCatalog/serviceLayer.html) describes Service Layers as an interface between the application and the client layers (browsers, other user interfaces, JSON APIs, etc). However, as described in his [section on Anemic Domain Models](https://martinfowler.com/bliki/AnemicDomainModel.html), many people have overused the Service Layer. As a result, the Service Layer often sucks up the majority of the logic from the Domain Models, and these models often become simple data objects that are almost only just setters and getters. This situation is called an Anemic Domain Model.

Although many object-oriented programming thought leaders consider the Anemic Domain Model as an anti-pattern, in reality, it is very common and in fact, I see more Anemic Domain Models than I see Rich Domain Models. Although I, like Martin Fowler, am not fond of these, given the current situation, it is worthwhile to understand how to work with this pattern.

## Common characteristics of a Service Layer

### Stateless or very little state

One of the issues that I have with Services is that they lack a common definition and come in all sorts of varieties. However, there is one common theme that is shared. That is, they mostly do not have any state. If they do have any state, it is generally constant throughout the lifecycle of a single request, and therefore it's behaviour stays constant within that scope. This tells us what Services are, and how we can use them effectively.

### Procedural

The lack of state means that Services will mainly make use of [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming). That is, Services will typically not use object-oriented programming techniques like encapsulation, polymorphism or inheritance. In particular, encapsulation is dependent on an object having both code and data in the same place. Instead, programs will depend upon modules, subroutines, if statements and for/while loops to describe the logic.

This can be easier to understand, especially for programmers who are not yet familiar with object-oriented programming. Writing code with just if statements, for/while loops and subroutines is easier to understand.

If you are no longer using encapsulation and co-locating your data and logic, one may question why you are using Service "objects" at all. Couldn't you just use static methods on classes? This would allow you to use Services without calling "new" each time, and would allow you to type less characters.

However, there is a good reason to use Service objects.

By using Service objects and holding them inside instance variables, you can use "Dependency Injection". This means that you can swap out the implementation of the Service at runtime, just by changing the object inside that instance variable. It will make your code less coupled, and allow you to write test more easily. These are both very important if you want your code to be maintainable.

### Large number of arguments

With encapsulation, most of the data that an object needs to respond to a message reside within the object itself. It is not necessary to send in all the data in as arguments from the outside, since it will already be available to the object. As a result, object-oriented programs tend to have only a few arguments at most. 

On the other hand, without encapsulation, you will need to send in all the data each time. Therefore, your services will typically have functions that require a lot of arguments. This can become tedious.

## Hiding implementation

Service objects allow you to hide complex implementation behind a simple public interface. For example, if the logic is complex and you need to create a lot of small functions, you can keep these functions private and hide them from the consumer of the Service.

This allows you to disperse the complexity of a system into many components. Each component can have a small public interface, even if the implementation is complex. Ideally, you could have Services which each have a single responsibility.
