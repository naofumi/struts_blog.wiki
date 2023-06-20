## Summary

This is a page to demonstrate an issue with OGNL in the HTTP request parameter key names.

In the "Sending a POST" example, we are sending `user.admin=true`. However, this Action was not intended to allow users to set their `admin` status.

The problem is, with OGNL directly accessing the `User` object, we cannot prevent the Action from setting the `admin` value. To block this value from being persisted into the database, we need to take extra measures.

This is discussed [here](https://github.com/naofumi/struts_blog/wiki/CRUDInStruts#creating-and-updating-in-struts).

## Examples

Replace `node0e2ggxpa8xao8gcw6y8adhr7r1.node0` with the value of your current `JSESSIONID` cookie. You can find this in your browser developer tools.

Accessing the admin/users/new action
```sh
curl --cookie "JSESSIONID=node0e2ggxpa8xao8gcw6y8adhr7r1.node0" http://localhost:8080/struts_blog/admin/users/new.action
```

Sending a POST request to the admin/users/create action
```sh
curl --cookie "JSESSIONID=node0e2ggxpa8xao8gcw6y8adhr7r1.node0" -X POST http://localhost:8080/struts_blog/admin/users/create.action -H "Content-Type: application/x-www-form-urlencoded" -d "user.email=curlUser@example.com&user.password=password&passwordConfirm=password&user.admin=true"
```
