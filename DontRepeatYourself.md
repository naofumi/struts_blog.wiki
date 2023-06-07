The presence of duplicate code is a code smell, and you typically want to avoid this. However, sometimes it is OK to have duplicate code. Here I will mention when I think duplicate code is OK.

## The problem

Reducing duplicate code is a worthy goal. However, depending on how it is done, it can have negative effects. In particular, it can make your code more difficult to understand. You should consider when, how and at what level it is appropriate to eliminate duplicate code.

### Example

Suppose you have two Action classes, ActionA and ActionB. Since I advocate for very simple Actions (skinny controllers), it is very possible that the two Actions will look almost identical.

**ActionA**
```java
public String execute() {
    this.posts = postDao();
    return SUCCESS;
}
```

**ActionB**
```java
public String execute() {
    this.users = userDao();
    return SUCCESS;
}
```

The question is, should we try to consolidate these two actions and put the common action into a super class?

I think this is a very bad idea. The issue is that the intent of the code becomes difficult to understand. When you read the code for an Action, you should immediately understand what it does, and reading the code for the Action is a very important part of that. Therefore, even if the code is duplicated, you should preserve that and you should never hide the method in a super class.

Typically, the Controllers are the centre of an application. When you first encounter new code, you will look at the Controllers to see what it is doing. Therefore, the intention of the code (what it does) should be prominently expressed in there. If you need to duplicate a small bit of code to do this, then this should have higher priority than reducing duplication.

The same can often be said of Views. Trying too hard to reduce duplication in the View can make it difficult to compare the JSP to HTML. Of course you should try to reduce duplication, but always make sure that you can easily understand how the HTML structure that you see in the browser's development tool will correspond to your JSP code.