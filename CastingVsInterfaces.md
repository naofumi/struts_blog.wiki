Here I would like to discuss Casting, and how much we should be using it. I will talking about the type of Casting that is specifically called [Down Casting](https://en.wikipedia.org/wiki/Downcasting).

As mentioned in the above Wikipedia link, Down Casting is when you cast a parent class to a subclass. For example, when you cast an Animal object to a Cat object. 

> In [class-based programming](https://en.wikipedia.org/wiki/Class-based_programming), downcasting or type refinement is the act of [casting](https://en.wikipedia.org/wiki/Type_conversion) a reference of a base class to one of its derived classes.
>
> In many [programming languages](https://en.wikipedia.org/wiki/Programming_languages), it is possible to check through [type introspection](https://en.wikipedia.org/wiki/Type_introspection) to determine whether the type of the referenced object is indeed the one being cast to or a derived type of it, and thus issue an error if it is not the case.
>
> ...
>
> In this approach, Down Casting prevents the compiler from detecting a possible error and instead causes a run-time error. 

Casting will allow you to work around compile-time errors. Essentially, casting is telling the compiler "Trust me. All the object that you will encounter at runtime will implement the methods that you need. Don't worry!". However, this will come at the cost of reduced type safety, and the possibility that you will encounter a type error at runtime -- you might be lying to the compiler.

Therefore, 

1. If you can avoid casting, then you generally should. 
2. If you need to cast, then check the type before doing the cast to prevent errors at runtime.

[This Stack Overflow article](https://stackoverflow.com/questions/36158826/java-best-practice-casting-objects-vs-interfaces) describes how you can avoid casting by using Generics, and how you can check the type if you need to cast.

## Example with the BaseDao.createAndReturnSaved() method

While refactoring the Daos in the current project, we moved the following method to `BaseDao`. `BaseDao` is the parent class for `PostDao`, `UserDao`, `MailDao` etc., and it provides common methods for simply queries to the database.

```java
public T createAndReturnSaved(T object) {
    try (Connection conn = getConnection()) {
        PreparedStatement ps = preparedStatementForCreateAndReturnSaved(conn, object);
        ps.executeUpdate();

        object.setId(getIdOfLastInsert(conn));

        return object;
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}
```

`PostDao`, `UserDao` and `MailDao` handle the `Post`, `User` and `Mail` models respectively. Each of them are simple Java Beans (just a constructor, private fields, and getters/setters).

When calling the `createAndReturnSaved()` method, we send in either of the `Post`, `User` and `Mail` models as the argument.

The problem is that the compiler cannot confirm that the `setId()` method will exist on the passed in argument (`object`) and hence raises a compile error.

Non-exhaustive list of solutions
1. Tell the compiler that the `object` argument implements `setId()`
   1. We could create a superclass for `Post`, `User` and `Mail` and implement `setId()` in that superclass. The `createAndReturnSaved()` argument will by typed to this superclass.
   2. Restrict the class generics to `Post`, `User` and `Mail` by using a Type intersection like `T <Post & User & Mail>` instead of a simple `T`. --> Actually this doesn't work because `Post`, `User` and `Mail` are all classes and hence the compiler will be confused as to which method implementations to use. It apparently will work if only one is a class and the others are interfaces, because then there will only be one method implementation for the compiler to consider.
   3. Create an Interface that ensures that `setId()` is implemented, and implement it on the `Post`, `User` and `Mail` models. The class generics should be restricted to this Interface.
2. Tell the runtime to check whether `object` belongs to a class that implements `setId()`
   1. Check the type of the argument at runtime and cast it to either `Post`, `User` or `Mail` based on what it is.

There are pros and cons to each approach, and your choice will depend on how you want to design your feature.

## Thoughts

One of the reasons why people do not do enough refactoring and the code base that they work on remains full of duplicates is, in my opinion, because it is sometimes just hard to do so. It is not necessarily the result of a rushed schedule and developers not having enough time to do so. It can be just due to lack of mastery. Also, as mentioned in the Stack Overflow article, your programming language may not support it well like Java before the introduction of Generics, in which case the techniques may be a bit more complicated.

The solution here is to learn the necessary techniques, and also to learn how to work around your programming language's limitations, if any remain. I think the best way to learn is by actually bumping into the problems and then solving each one.