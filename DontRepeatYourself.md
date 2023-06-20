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