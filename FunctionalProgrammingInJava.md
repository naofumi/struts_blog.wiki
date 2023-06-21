## Summary

[Functional programming](https://en.wikipedia.org/wiki/Functional_programming) is often mentioned as the new paradigm in programming after object-oriented programming. Like many paradigms, it is multi-faceted and rather complicated. Some of the features are useful mostly in a specific context (for example, concurrent/parallel programming), but not so useful in web programming (where each request/response cycle is typically a single thread).

On the other hand, some of the ideas are applicable to object-oriented programming and will help you write cleaner programs. Here, I would like to think about the essence of Functional Programming, and how I use the concepts when writing programs in object-oriented languages like Ruby, PHP and Java.

Just a disclaimer. I program mostly in Ruby, and I do not have much experience with Functional Programming. This is just about how I can use some concepts to write better object-oriented code.

Here is [a great video to cut through the cruft and to go straight into the essence of Function Programming](https://youtu.be/l0ruvPCQh9I) by Richard Feldman.

## Avoiding mutations and side effects

The video above concludes that the essence of Function Programming is to avoid mutations and side effects. "Mutation" is to change values. "Side Effects" is to cause a change other than calculating a return value. Together, what this means is that as much as possible, we should strive to write code that does not change values or the instance variables in the system, or change state outside the system.

Of course, for an application to be useful, we will have to change values in a database for example so we cannot actually avoid mutations or side effects. Otherwise the application will do nothing.

What "avoiding mutations and side effects" means is that changing values and state should be moved to the edges of the system. The core calculation logic should be as free of side effects as possible, and any side effects that are necessary for the program to be useful, should be intentionally performed at the boundaries of the system.

Below is a simple example where I update a User. I get the User object from the database and then modify it with values from the HTTP form. I then save it into the database.

The purpose of this action is to update the database so obviously there will be side effects. What I wanted to clarify in my code is exactly when these side effects are happening, and what the scope is.

1. `userDao.find(user.getId())` is what you would call a pure function. It does not have any side effects and it does not change the state in my system.
2. `updateUserFromForm(exisitingUser)` mutates the value of `exisitingUser`. This is very explicit from the method name and it is clear that we have a side effect. Because of this explicitness, we also know that the only thing that is being changed is `existingUser` and since this is a local variable, we know that the scope of this mutation is limited to this action only.
3. `userDao.update(exisitingUser)` mutates the `existingUser` but this time in the database. This is also very explicit because the `update` method belongs to the `userDao`. We know that this mutation will be persisted.

The action is clearly separated into 3 separate sections.

1. We first collect the information necessary to process the request. Part of this is getting data from the database, but it also involves processing of the HTTP parameters.
2. We then do calculations on that information and get the result. In the code below, the calculation results will be returned as modifications to the `existingUser` object. Note that this object only exists in a local variable and so the state of the system outside of this request will not change. From the outside, we has still not yet done any mutations.
3. We save to the database. This is where the mutation to the system happens. It is isolated and separated from the querying and the calculation phases and is very explicit in the Action code.

The lessons from Function Programming have encouraged me to enforce this style. It makes it much easier to reason about the code and I find it easier to understand what state the system is at any given time.

```java
public String execute() throws UnauthenticatedException {
    authenticate();

    User exisitingUser = userDao.find(user.getId());
    updateUserFromForm(exisitingUser);

    if (userDao.update(exisitingUser)) {
        return SUCCESS;
    } else {
        return ERROR;
    }
}
```

## Passing functions as arguments to methods

This is not part of the essence of Functional Programming, but is nonetheless a very useful technique to clean up your code. It provides you with a lightweight alternative to creating classes and subclassing. It is actually often used in jQuery and JavaScript in general, so I think it's useful to get used to it in Java as well.

I have discussed this with examples [here](https://github.com/naofumi/struts_blog/wiki/ComplicatedDRY#using-java-lambdas).