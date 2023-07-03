## What are Service Layers?

Martin Fowler [P of EAA describes Service Layers](https://martinfowler.com/eaaCatalog/serviceLayer.html) describes Service Layers as an interface between the application and the client layers (browsers, other user interfaces, JSON APIs, etc). However, as described in his [section on Anemic Domain Models](https://martinfowler.com/bliki/AnemicDomainModel.html), many people have overused the Service Layer. As a result, the Service Layer often sucks up the majority of the logic from the Domain Models.

Since this is a very common pattern, I would like to discuss some ideas on coping with this.

## Common characteristics of a Service Layer

### Stateless or very little state

Despite a large variety in how Services are defined and how they are implemented, one common theme is that they do not have state. If they do have state, it is generally constant throughout the lifecycle of a single request, and therefore it's behaviour stays constant within that scope.

### Procedural

This is a result of the above. One of the major definitions of object-oriented programming is the co-location of data and behaviour. That is, objects possess data and that data influences the results of method calls. Encapsulation is the idea that objects will have both the necessary data and the code to respond to messages, with minimal instruction from outside of the object.

Since Services are generally stateless, almost by definition, they are not used in the object-oriented style. Instead, they are procedural. Code using Services will treat them as name-spaced functions. Services (and the methods that they contain) will always be called together with the data that they need and will affect. Although you can use Services to manage your methods in a hierarchy if they are built onto a object-oriented programming language, they will not use encapsulation as a way to manage your logic.

### Large number of arguments

With encapsulation, most of the data that an object needs to respond to a message reside within the object itself. It is not necessary to send in all the data in as arguments from the outside, since it will already be available to the object. As a result, object-oriented programs tend to have only a few arguments at most. 

On the other hand, without encapsulation, you will need to send in all the data each time. Therefore, your services will typically have functions that require a lot of arguments.

## Working with a Service Layer

One benefit of Services is that they help you to create a lot of small methods and to hide them as private. Also, since they do not depend on state, they can be easier to understand.

