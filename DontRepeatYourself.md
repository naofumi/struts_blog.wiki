The presence of duplicate code is a code smell, and you typically want to avoid this. However, sometimes it is OK to have duplicate code. Here I will mention when I think duplicate code is OK.

## The problem

Reducing duplicate code is a worthy goal. It allows you to keep the same logic in the same place. As a result, when you need to change the logic, you only have to change your code in one place. This makes it significantly easier to change and maintain your code.

However, depending on how it is done, it can have negative effects. In particular, it can make your code more difficult to understand. You should consider when, how and at what level it is appropriate to eliminate duplicate code.

### Example

Suppose you have two Action classes, PostIndexAction and UserIndexAction. Since I advocate for very simple Actions (skinny controllers), it is very possible that the two Actions will look almost identical.

```java
class PostIndexAction {
    ...
    public String execute() {
        this.posts = postDao.getAll();
        return SUCCESS;
    }
    ...
}
```

```java
class UserIndexAction {
    ...
    public String execute() {
        this.users = userDao().getAll();
        return SUCCESS;
    }
    ...
}
```

The question is, should we try to consolidate these two actions and put the common action into a super class? For example, we could write the code like this.

```java
abstract class BaseIndexAction {
    ...
    public String execute() {
        prepareObjects();
        return SUCCESS;
    }
    ...
}
```

```java
class PostIndexAction extends BaseIndexAction {
    ...
    protected void prepareObjects() {
        this.posts = postDao.getAll();
    }
    ...
}
```

```java
class UserIndexAction extends BaseIndexAction {
    ...
    protected void prepareObjects() {
        this.users = userDao().getAll();
    }
    ...
}
```

I think this is a very bad idea. The issue is that the intent of the code becomes difficult to understand. 

When you read the code for an Action, you should immediately understand what it does. This means that the `execute()` should stand out and not be hidden in a super class. Even if it results in duplication, conveying intent is much more important.

Typically, the Controllers (Actions) are the centre of an application. When you first encounter new code, you will look at the Controllers to see what it is doing. Therefore, the intention of the code (what it does) should be prominently expressed in there. If you need to duplicate a small bit of code to do this, then this should have higher priority than reducing duplication.

The same can often be said of Views. Trying too hard to reduce duplication in the View can make it difficult to compare the JSP to HTML. Of course you should try to reduce duplication, but always make sure that you can easily understand how the HTML structure that you see in the browser's development tool will correspond to your JSP code.

## Conclusion

DRY (Don't Repeat Yourself) is an important goal. However, it should not be dogma. There are places where it makes a ton of sense, and places where we should intentionally be repetitive.

Code is at its heart, communication between human beings. As such, there are no absolute rules. All that you have are a variety of techniques that you can use to do this more efficiently. Understanding the context, being aware of what information you wish to convey to the reader is the most important thing. All other patterns and rules are merely tools that you use to achieve better transfer of information. DRY is no different. If and when it actually detracts you from this, don't use it.

## Personal Opinion

Although I have never seen this discussed elsewhere, I strongly believe that the Models, Views, and Controllers have different requirements when in comes to DRY.

Models are like the core of the application. They will be read and modified in many different pages. Model code will be exercised many times and in many different ways. Models need to be the most abstract and generalised. Similar to database normalisation which is also a Model-level concern, duplication should be taken seriously and mostly avoided. This is the core. It must be tight. It must be reliable. It must be correct. In my opinion, Models should generally be DRY. The only case where DRY will be accepted, is when you are still exploring the domain and you don't yet have a good idea how you should DRY things up. In these cases, you may want to keep the internals more flexible that you will ultimately need to, and having duplicate code may help you. As you understand the requirements better, then you may start DRYing things up.

As you move towards the Controllers and Views, you are expanding outwards towards the specific requirements that each individual page has. You are creating the interface with humans, which are notoriously illogical. You are entering the realms of marketing, user experience and design -- the fuzzy world. In these layers, you have to be flexible. You have to adapt. You have to have repeat the same message more than once. Here, you have to give yourself more flexibility. You should relax your requirements for DRYness. 

Having said that, consistency is an important principle in design. Designers often start with restricting the number of colours allowed on a page to a mere handful. They strive to present a consistent look and feel by standardising margins and paddings, font sizes, border widths and many other things. DRY helps you to achieve this.

So in my opinion, Models should generally be kept DRY. However, for controllers and views, you have to be more flexible. You have to accommodate duplicate code, while at the same time introducing DRY techniques when it will help you create a consistent user experience.

There is also a beauty in repetitiveness and sameness. This is true in many forms of poetry. Japanese Haiku require that you only use the same number of syllables to write your prose. English poems require that the end of each phrase rhymes with what came before. This sameness creates a rhythm that makes it easy and natural for human beings to process. Humans are better at understanding what they expect. Adapting to new things causes stress and is more difficult to do. If your code reads like prose, then there is not need to DRY it up. Leave that duplication alone. It may be part a vital part of the song. 

This is also why I like the idea of REST. REST suggests that your Actions and your Controllers should be restricted to 7 actions -- index, show, new, create, edit, update and delete. If you make most concepts in your application into a Resource, then you can model the behaviour of your application to the application these 7 actions to your resources. You are consciously creating repetition. You are coercing your application into a collection of the same things. This provides rhythm and beauty. It's OK for your Actions and Controller to look much the same, if they are following this rhythm. In this case, they are no longer duplication that needs to be avoided. They become the refrains of the song.