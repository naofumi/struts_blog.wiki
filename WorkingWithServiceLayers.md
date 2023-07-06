## What are Service Layers?

Martin Fowler [P of EAA describes Service Layers](https://martinfowler.com/eaaCatalog/serviceLayer.html) describes Service Layers as an interface between the application and the client layers (browsers, other user interfaces, JSON APIs, etc). However, as described in his [section on Anemic Domain Models](https://martinfowler.com/bliki/AnemicDomainModel.html), many people have overused the Service Layer. As a result, the Service Layer often sucks up the majority of the logic from the Domain Models, and these models often become simple data objects that are almost only just setters and getters. This situation is called an Anemic Domain Model.

Although many object-oriented programming thought leaders consider the Anemic Domain Model as an anti-pattern, in reality, it is very common and in fact, I see more Anemic Domain Models than I see Rich Domain Models. Although I, like Martin Fowler, am not fond of these, given the current situation, it is worthwhile to understand how to work with this pattern.

## Common characteristics of a Service Layer

### Stateless or very little state

One of the issues that I have with Services is that they lack a common definition and come in all sorts of varieties. However, there is one common theme that is shared. That is, they mostly do not have any state. If they do have any state, it is generally constant throughout the lifecycle of a single request, and therefore it's behaviour stays constant within that scope. This gives us an idea of what Services are, and how we can use them effectively.

### Procedural

The lack of state means that Services will mainly make use of [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming). That is, Services will typically not use object-oriented programming techniques like encapsulation, polymorphism or inheritance. In particular, [encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) is dependent on an object having both code and data in the same place, and therefore Services by definition cannot use encapsulation. Instead, Services will depend upon procedural tools like modules, subroutines, if statements and for/while loops to describe the logic.

The inability to use object-orientation is not necessarily detrimental, especially if you do not have a strong domain model. Procedural programming can be easier to understand, especially for programmers who are not yet familiar with the concepts of object-oriented programming, and how to use it to model business domains. Writing code with just if statements, for/while loops and subroutines is easy to understand since all you have to do is to follow the procedure.

### Services vs. simple functions

If you are no longer using encapsulation and co-locating your data and logic, you may question why we are using Service "objects" at all. Couldn't you just use static methods on classes? This would allow you to use Services without calling "new" each time, and would allow you to type less characters.

However, there is a good reason to use Service objects.

By using Service objects and holding them inside instance variables, you can use "Dependency Injection". This means that you can swap out the implementation of the Service at runtime, just by swapping the object inside that instance variable. It will make your code less coupled, and allow you to write unit tests more easily. These are both very important if you want your code to be maintainable.

### Large number of arguments

With encapsulation, most of the data that an object needs to respond to a message reside within the object itself. It is not necessary to send in all the data in as arguments from the outside, since it will already be available to the object. As a result, object-oriented programs tend to have only a few arguments at most. 

On the other hand, without encapsulation, you will need to send in all the data each time. Therefore, your services will typically have functions that require a lot of arguments. This can become tedious and difficult to follow.

## Why would you use a Service Layer

In my opinion, the benefit of a Service Layer typically boils down to the following three things.

### Service Layers allow you to reduce the amount of logic in the Controller/Action layer

You will often find your Controllers accumulating a lot of logic. Your action methods may become hundreds of lines long. This is typically a bad situation. You want to move your logic out of the Controllers.

You can reduce controller logic using an object-oriented approach or a procedural approach.

In the object-oriented approach, you first think about the Domain Model that has the main responsibility for this action. If none currently exist, you may need to create one. You model your logic in terms of the Domain Model and move the majority of your logic to these.

In the Service approach, you do not have to think about modelling in terms of the Domain Model. In fact, you do not have to do any modelling at all. All you do is to extract your logic into a method, passing in any instance variables through the arguments so that the new method itself does not reference any state in the Controller, and then move that method to a Service class. Since this is a much simpler approach, in my experience, many developers tend to use the Service approach.

### It allows you to do Unit testing more easily

For example, if you had a `isLogin()` function in the Controller, this would typically directly access the session and retrieve information related to the logged-in user. If you wanted to test this in the Controller, you would need to figure out a way to manipulate the session inside the test harness. Depending on your framework and how testing is supported, this can be difficult.

On the other hand, if you had a `isLogin()` function in a Service, and you passed in the relevant session value as an argument when calling this from the Controller, then the `isLogin()` function becomes easier to test. You just call this function inside the test harness with any arguments that you wish. You do not have to manipulate the session anymore.

Therefore, if you have complex logic in the Controller, extract it into a Service object (or any object for that matter), and unit test the logic there. Testing the complex logic when the code lives inside the Controller will be tedious at best.

### It allows you to share code between unrelated Controllers

In Java, multiple inheritance is not allowed and mechanisms like mix-ins are also not available. To share code between two different classes that do not have a common ancestor in the class hierarchy, you will typically use composition. Services are a way to implement composition.

## Working with apps with a Service Layer

### Use Dependency Injection

The main benefit of Services is that you can easily write Unit Tests. There are two aspects to this.

1. Unit testing of Services is simpler than unit testing of Controllers/Actions. This is because Service are typically designed with very few dependencies, whereas Controllers/Actions have to manage receiving HTTP requests, getting data from the database (either directly or indirectly), managing state (authorisation, cookies) and tend to have a lot.
2. By removing business logic from the Controllers/Actions and stuffing them into the Service layer, it becomes easier to unit test the Controller/Actions.

To benefit from this, it is essential that the dependencies are managed using Dependency Injection. Unfortunately, many developers who use Services

### Small Services based on functionality

To allow Services to share code, each Service should have a clearly defined function, and should generally focus on that function only. For example, having a service that provides authentication features is good. A service that provides logging features is good. A service that provides persistence for a certain model is good. You can look these up and reuse them in multiple Controllers.

On the other hand, a Service Layer where each Controller has its own distinct Service will discourage code reuse. Any code written in one Service, almost by definition, will not be shared with other Services, since code will be intended to be used by its associated Controller only.
