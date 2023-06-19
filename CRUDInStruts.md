## Summary

In most web applications, you will be doing a lot of simple CRUD (Create, Read, Update, Delete). This is particularly true if you are working on a admin screen. Additionally, if you are employing a RESTful design, each interaction will be modelled as a GET, POST, PUT, PATCH, DELETE of a resource and so you are effectively doing CRUD for every single action.

Therefore, it is very important to have a very good grasp of how to do CRUD in your framework of choice, and how you can modify this to suit the variety of needs that you will need to implement.

Although CRUD is basic, it is far from simple. CRUD involves a lot of tasks.

1. Receiving information from the HTTP parameters.
2. You must also manage HTTP quirks like how checkboxes are handled.
2. Casting the HTTP parameters (all strings) to the correct types if necessary.
3. Validating the values, generating error messages and showing the appropriate error page together with error messages.
3. Rejecting unwanted HTTP parameters. This is often called mass-assignment protection.
4. If allowing partial updates, merging the values from the HTTP parameters with those in the database.
5. Redirecting after a create or update.
6. Showing a flash message after a successful create, update or deletion.
7. Transferring the values from the controller (action) to the view template for display. If you are sending a JSON response, you have to consider how to create JSON in the required format.

If you have a good idea of CRUD, and have a good template from which to work from, you will be able to churn out various pages very quickly. Since you will be repeating a well-trodden path with minimal and intentional variations to accommodate a variety of requirements, your code will be similar for all your actions, making it very easy to read and understand, and also relatively bug-free since you are writing code that you have used many times before.

I therefore encourage you to study CRUD very carefully and fully understand what you are doing. Various frameworks have different ways of doing things, so never assume that the way to do CRUD in one framework can easily be translated to another (in my experience, this is not the case).

## CRUD in Struts

Struts provides various features for CRUD. There is no single best practice that is promoted and instead there are many techniques that can be adopted.

For example, with Create and Update
1. You can directly receive the HTTP parameters in the setters defined in the Action, and use this to update your models.
2. You can expose a model as a getter in the Action, and then allow Struts to directly set values on the model using OGNL.
3. You can use [Model Driven Actions](https://struts.apache.org/core-developers/model-driven) which will directly access the Model in the Action.

You can also use the Prepare Interceptor and the Params Interceptor to tailor how you prepare the backing model before assigning values via OGNL.

As a result, I have struggled to understand what is the best practice for CRUD. Here I would like to discuss the various approaches, and show what I feel is the cleanest and simplest approach that also satisfies security concerns.

## Pros and cons

### Directly specifying the values to expose to the view by directly setting getters and setters in the Action

1. This can get tedious and messy if you have a lot of fields.
2. It is safe when creating and updating since OGNL cannot set any unintended fields.

Show
```java
public class ShowAction extends ActiveSupport {
    private UserDao userDao = new UserDao();

    public String execute() {
         this.user = userDao.find(id);
         return SUCCESS
    }

    public String getName() {
        return user.name;
    }

    public String getEmail() {
        return user.email;
    }
}
```


Create
```java
public class CreateAction extends ActiveSupport {
    private UserDao userDao = new UserDao();
    private String name;
    private String email;

    public String execute() {
         User user = new User();
         user.setName(name);
         user.setEmail(email);
         userDao.create(user);
         return SUCCESS
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }

    public String setName(String name) {
        this.name = name;
    }

    public String setEmail(String email) {
        this.email = email;
    }

}
```

### Exposing a backing model and allowing the view to access fields via OGNL

1. This allows for simpler code.
2. The HTTP parameter keys are evaluated as OGNL and can access any field in the `User` object.
   A malicious user can easily change values that the developer did not intend to expose.

Show
```java
public class ShowAction extends ActiveSupport {
    private UserDao userDao = new UserDao();
    private User user;

    public String execute() {
         this.user = userDao.find(id);
         return SUCCESS
    }

    public User getUser() {
         return user;
    }
}
```


Create
```java
public class CreateAction extends ActiveSupport {
    private UserDao userDao = new UserDao();
    private User user;

    public String execute() {
         userDao.create(user);
         return SUCCESS
    }

    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }
}
```

### Exposing a backing model via OGNL but using a separate model for saving to the database

1. This is shown below, and is intended to be a hybrid between the two approaches.
2. For GET actions where we just display data, we simply expose the backing model. The view will be
   able to access any data on the backing model via OGNL.
3. For POST actions where we allow updating of data, we allow the data to be set to the OGNL model
   via OGNL. However, the data has to be transferred intentionally to a separate model before
   saving to the database. Each value will be transferred without OGNL, thereby effectively whitelisting
   the values to be saved.
4. The backing model can be the same class as the Domain model to be persisted. However, we can use a different one
   if the Domain model is complex and we want to minimise direct exposure.


## Creating and Updating in Struts

When setting values on the User object with Struts, we use OGNL. In fact, [HTTP parameter keys are evaluated as OGNL](https://struts.apache.org/core-developers/parameters-interceptor) and call methods on the Action.

When we use HTTP parameter keys like `user.email`, Struts sends `getUser()` to the Action (and creates a new instance if this returns null), and then sends `setEmail()` to that instance with the HTTP parameter value as the argument.

This is nice, but often you need to be more restrictive. In many cases, you will only be updating a limited set of fields and not every single one. There may also be some fields that you want to protect and prevent the UI from directly updating. With just OGNL and direct access to the User object, it's hard to control this.

We also need to note that the HTTP parameters can be easily forged by malicious users. Anybody can send any HTTP parameter key that they wish, not only the ones that we provide in the HTTP form input fields. A malicious user could abuse OGNL and set a field that we intended to hide. For example, a User may have a `adminRole` attribute that should only be set by administrators. However, OGNL can set this value without restriction.

Some examples

1. Suppose that we have a `User` object that has a `isAdmin` field that specifies whether that User has admin permissions or not. This field can only be set by other admins, and cannot be set by ordinary users. We need to restrict the ability to update this value based on the permissions of the current user. This cannot be enforced by OGNL.
2. Suppose that we can edit the `User` object. We use a page where we can enter the `email`, `password` and `passwordConfirm` values to edit the user. If we leave the `password` and `passwordConfirm` fields empty, submitting the form will only update the `email` but on the `password`. However, OGNL will update the fields on the backing object indiscriminantly.

## Example Create

```java
public class CreateAction {
    UserDao userDao = new UserDao();

    // The `user` object is where HTTP parameter key-values (`user.id`, `user.email`, `user.password`, `user.passwordConfirm`) 
    // are captured. It is not what is directly saved to the database and it is intended to be just a direct representation of
    // the HTTP parameters after type conversions. It is convenient to use a new instance of the same Domain model (`User`) for this since
    // it is easy to map when transferring information, but if the Domain model is more complex, then it makes sense to have
    // a dedicated model for this.
    //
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
}
```

## Example Update

```java
public class UpdateAction {
    UserDao userDao = new UserDao();

    // The `user` object is where HTTP parameter key-values (`user.id`, `user.email`, `user.password`, `user.passwordConfirm`) 
    // are captured. It is not what is directly saved to the database and it is intended to be just a direct representation of
    // the HTTP parameters after type conversions. It is convenient to use a new instance of the Domain model for this since
    // it is easy to map when transferring information, but if the Domain model is more complex, then it makes sense to have
    // a dedicated model for this.
    //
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
         
        // Here we control when the password gets set (when it is not blank).
        // This control is not possible with OGNL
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