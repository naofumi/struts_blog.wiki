## Summary

Struts provides various features for CRUD (Create, Read, Update, Delete). There is no single best practice that is promoted and instead there are many techniques that can be adopted.

For example, with Create and Update
1. You can directly receive the HTTP parameters in the setters defined in the Action, and use this to update your models.
2. You can expose a model as a getter in the Action, and then allow Struts to directly set values on the model using OGNL.
3. You can use [Model Driven Actions](https://struts.apache.org/core-developers/model-driven) which will directly access the Model in the Action.

You can also use the Prepare Interceptor and the Params Interceptor to tailor how you prepare the backing model before assigning values via OGNL.

As a result, I have struggled to understand what is the best practice for CRUD. Here I would like to discuss the various approaches, and show what I feel is the cleanest and simplest approach that also satisfies security concerns.

## Creating and Updating in Struts

When setting values on the User object with Struts, we can use OGNL.

When we use HTTP parameter keys like `user.email`, Struts sends `getUser()` to the Action (and creates a new instance if this returns null), and then sends `setEmail()` to that instance with the HTTP parameter value as the argument.

This is nice, but often you need to be more restrictive. In many cases, you will only be updating a limited set of fields and not every single one. There may also be some fields that you want to protect and prevent the UI from directly updating. With just OGNL and direct access to the User object, it's hard to control this.

We also need to note that the HTTP parameters can be easily forged by malicious users. Anybody can send any HTTP parameter key that they wish, not only the ones that we provide in the HTTP form input fields. A malicious user could abuse OGNL and set a field that we intended to hide. For example, a User may have a `adminRole` attribute that should only be set by administrators. However, OGNL can set this value without restriction.

In UserAction.java, I only want to update the email if the password (and passwordConfirm) field is blank. I need to control when the `password` field is updated.

Here, I am separating the OGNL updated User object from the one that will actually be stored in the database. I am using the OGNL update User object as a Form object that simply temporarily stores the values from the HTTP request. This Form object will not be stored in the database. Instead, we retrieve the existing User from the database and selectively update fields on this instance based on the values in the Form object.

For any Actions that save values to the database, I think this is how we should do it. We should not let OGNL directly set values that may be saved to the database. Instead, we should insist that each field is set deliberately. The instance that OGNL generates should merely be a temporary Form object that stores the HTTP parameter values, and should never be directly saved to the database.

1. HTTP parameter values will be set into the Form object (generation of the Form object and setting values will be done by OGNL)
2. The `execute()` action will load the previous instance from the database and selectively update it with values from the Form object. The fields to be updated should be purposefully selected with whitelisting.
3. The updated previous instance should be saved to the database.

### Example Create

```java
public class CreateAction {
    UserDao userDao = new UserDao();

    // The `user` object is where HTTP parameter key-values (`user.id`, `user.email`, `user.password`, `user.passwordConfirm`) 
    // are captured. It is not what is directly saved to the database and it is intended to be just a direct representation of
    // the HTTP parameters after type conversions. It is convenient to use a new instance of the Domain model for this since
    // it is easy to map when transferring information, but if the Domain model is more complex, then it makes sense to have
    // a dedicated model for this.
    // Below, I refer to this model as a `form`.
    private User user;

    public String execute() {
        User newUser = createUserFromForm();
        this.user = userDao.createAndReturnSaved(newUser);

        return SUCCESS;
    }

    private User createUserFromForm() {
        User newUser = new User();
        newUser.setEmail(user.getEmail());
        newUser.setPassword(user.getPassword());
        return newUser;
    }

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }

    @Override
    public String getTitle() {
        return "Create User";
    }
}
```

### Example Update

```java
public class UpdateAction {
    UserDao userDao = new UserDao();

    // The `user` object is where HTTP parameter key-values (`user.id`, `user.email`, `user.password`, `user.passwordConfirm`) 
    // are captured. It is not what is directly saved to the database and it is intended to be just a direct representation of
    // the HTTP parameters after type conversions. It is convenient to use a new instance of the Domain model for this since
    // it is easy to map when transferring information, but if the Domain model is more complex, then it makes sense to have
    // a dedicated model for this.
    // Below, I refer to this model as a `form`.
    private User user;

    public String execute() {
        User exisitingUser = userDao.find(user.getId());
        updateUserFromForm(exisitingUser);

        if (userDao.update(exisitingUser)) {
            return SUCCESS;
        } else {
            return ERROR;
        }
    }

    private void updateUserFromForm(User exisitingUser) {
        exisitingUser.setEmail(user.getEmail());
        if (!user.getPassword().isBlank()) {
            exisitingUser.setPassword(user.getPassword());
        }
    }

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }
}
```