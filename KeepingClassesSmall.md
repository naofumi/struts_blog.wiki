## Summary

As you develop your application and you add more and more features, your size of your code will grow. In many cases, you will see each class getting bigger and bigger.

As your classes get bigger, they become more difficult to manage. If they start exceeding 200 lines of code, scrolling in your editor becomes and issue. You can no longer scan and see what methods the class has, and what the class is doing. You no longer have a feel for the responsibility that the class covers.

One thing that you can immediately start doing is to reorder your methods and group them by areas of responsibility. This works well up to a point, but beyond that, you need to do more.

The obvious solution is to split your class up into separate files. Here I would like to discuss some ways to do this.

## The example

In the BaseAction class, we have methods that handle authentication. You can see that these methods already take up a significant amount of space. Furthermore, these four methods are related to the same authentication feature and nothing else. Therefore, if we could put this in a separate place, that would help organise the code and also keep the BaseAction class small.

The BaseAction class is the super class for all of the Actions in this application, and you can easily imagine it getting larger and larger. I have not shown it here, but it already has functions for Flash messages. You might also add authorisation (permission) based messages in here. You might also add methods for handing common UI elements like navigation, sidebars or window titles. Therefore it is a good idea to start early and think of ways to keep this class small.

```java
public abstract class BaseAction extends ActionSupport implements SessionAware {
    protected Map<String, Object> sessionMap = new HashMap<String, Object>();

    User currentUser;

    ...

    public User getCurrentUser() {
        if (currentUser != null) {
            return currentUser;
        }

        return this.currentUser = getUserFromSession(sessionMap);
    }

    public boolean isLoggedIn() {
        return getCurrentUser() != null;
    }

    protected void authenticate() throws UnauthenticatedException {
        if (!isLoggedIn()) {
            setFlash("You must be logged in!");
            throw new UnauthenticatedException("You must log in to access the page");
        }
    }

    private User getUserFromSession(Map<String, Object> sessionMap) {
        Integer id = (Integer) sessionMap.get("user_id");
        if (id == null) {
            return null;
        }

        User user = new UserDao().find(id);
        if (user == null) {
            /*
             * If the user_id exists in the session but the User cannot be found in the database, then that means that
             * the session is broken. Therefore, invalidate it.
             * */
            if (sessionMap instanceof SessionMap) {
                ((SessionMap<String, Object>) sessionMap).invalidate();
            }
        }
        return user;
    }
}



```

## Creating new superclasses (Inheritance)

This is very easy to implement. You could put all the Authentication methods in to a new superclass (let's call this `AuthenticableAction`) and insert it into the inheritance chain.

Therefore, if you are looking at a `PostIndexAction` for example, the inheritance chain could be `PostIndexAction` > `AuthenticableAction` > `BaseAction`. However, this is kind of brittle. If you decide for example that you want the chain to be `PostIndexAction` > `BaseAction` > `AuthenticableAction`, you would have to change the class declarations for a lot of classes. There is also no actual meaning in the order of `AuthenticableAction` and `BaseAction`. This is completely arbitrary.

It is still manageable if the number of classes in the inheritance chain is limited, but as you add more features to your Actions, this can become complex and difficult to understand.

In general, creating new superclasses to solve this problem is not a good idea (and yes, I've tried this multiple times and regretted it in every case). 

## Interfaces with default methods

This is a new feature in Java 8. Similar features have existed in other languages, but this has been controversial ([Multiple Inheritance Deadly Diamond of Death problem](https://en.wikipedia.org/wiki/Multiple_inheritance)). Java's implementation is conservative and is lacking in flexibility, but I think it is safer.

This allows you to bring in methods from various interfaces, without thinking about the inheritance chain. Compared to normal inheritance however, you cannot create instance variables and you cannot read instance variables. Also, the methods have to be either `public` or `private` -- `protected` is not available. If this is not a problem, then this is a very clean approach.

## Composition

In Composition, you will create a class like `AuthenticationService` and hold this in a field of the `BaseAction`. The `AuthenticationService` object will contain most of the code for authentication, and `BaseAction` will delegate to the `AuthenticationService` when it needs to do authentication tasks.

To keep the interface of the `BaseAction` the same, so that each Action can just conveniently call `authenticate()` instead of `authenticationSerice.authenticate()`, you will typically have a set of delegation methods.

One additional benefit of Composition is that you are really breaking up the authentication code from the `BaseAction`. You are really separating the objects. This makes it easy to slot in Mock objects via dependency injection, making your code more testable. Despite the fact that you have to write delegation methods, [Composition is often preferred](https://en.wikipedia.org/wiki/Composition_over_inheritance).

To make it easy to do dependency injection and to better manage your dependencies, it is generally a good idea to keep the instance of the `AuthenticationService` as a field instead of calling `new AuthenticationService()` at the point of where you will use this.