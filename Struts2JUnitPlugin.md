## Summary

Web application frameworks often ship with a library that assists testing. For example, the official guide for Ruby on Rails has a [section devoted to testing](https://guides.rubyonrails.org/testing.html) and the framework provides several test cases which provide the test harnesses for testing various aspects of the application. Laravel also has various test cases, for example you can run HTTP tests using [`Tests\TestCase`](https://laravel.com/docs/10.x/http-tests) which is provided by the framework.

These test cases allow you to provide a more elaborate test harness than what is provided by the base testing library alone. The base testing library is sufficient to unit test specific classes and methods, but these test harnesses allow you to simulate how an HTTP request hits the router, goes to the controller, calls the database, etc. They allow you to run tests that integrate different parts of the system, and run them together.

Struts provides a similar library through [struts2-junit-plugin](https://struts.apache.org/plugins/junit/). Here I would like to show some of the ways you can use this to test basic CRUD.

### Index action

Here I am testing the Index action which in this case is where we show a list of posts.

I can test the following
1. `test_routes()` ensures that my `struts.xml` file is set up correctly, and the routes are connected to the actions. Note that I cannot add HTTP query parameters in the URL like `/admin/posts/index.action?search=foo`.
2. `test_execute_returns_success()` tests the response from my action. You can test the return value from the Action ("success", "input", etc.) but you will not get the HTML rendered from the JSP. The JSP file is not rendered during this test. You will however get access to the `response` object, which will give you HTTP status information and the JSP file that is to be rendered.
3. `test_execute_returns_posts()` tests the state of the action object after executing the action method. By querying its getters, you can check the values that will be sent to the JSP file.

Note that this action is protected and requires an authenticated user. Authentication requires a `user_id` key in the session, and this is set with the following snippet. I have tried other, more convenient ways to set the session. However, this one is the only one that has worked for me.

```java
actionProxy.getInvocation().getInvocationContext().withSession(new HashMap<>(Map.of("user_id", 1)));
```

```java
public class IndexActionWithStrutsTest extends StrutsTestCase {

    public void test_routes() {
        ActionMapping mapping = getActionMapping("/admin/posts/index.action");

        assertEquals("/admin/posts", mapping.getNamespace());
        assertEquals("index", mapping.getName());
    }

    public void test_execute_returns_success() throws Exception {
        ActionProxy actionProxy = getActionProxy("/admin/posts/index.action");
        actionProxy.getInvocation().getInvocationContext().withSession(new HashMap<>(Map.of("user_id", 1)));

        String result = actionProxy.execute();
        IndexAction action = (IndexAction) actionProxy.getAction();

        assertEquals(ActionSupport.SUCCESS, result);
        assertEquals(200, response.getStatus());
        assertEquals("/WEB-INF/content/admin/posts/index.jsp", response.getForwardedUrl());
    }

    public void test_execute_returns_posts() throws Exception {
        ActionProxy actionProxy = getActionProxy("/admin/posts/index.action");
        actionProxy.getInvocation().getInvocationContext().withSession(new HashMap<>(Map.of("user_id", 1)));

        actionProxy.execute();

        IndexAction action = (IndexAction) actionProxy.getAction();

        assertEquals(1, action.getPosts().size());
        assertEquals("My first Blog Post", action.getPosts().get(0).getTitle());
    }
}
```

### Create Action

The create action is where we send a POST request with the necessary parameter to create a new Post entry in the database.

1. `test_path_mapping()` tests that the URL is correctly mapped to the action.
2. `test_execute_with_valid_parameters_returns_success()` and `test_execute_with_invalid_parameters_returns_input()` test the action and verify that we get the expected return value from the action, and that the request has the desired HTTP status, and is pointing to the correct JSP file.

To set up the HTTP parameters, we can use `request.setParameter()`. However for the session information, we need to do `actionProxy.getInvocation().getInvocationContext().withSession(...);`.

Here, we are using the [Token Interceptor](https://struts.apache.org/core-developers/token-interceptor), and so we need to set this up the necessary tokens will be sent and that they will be verified. To do this, we set send the "struts.token.name" and "token" HTTP parameters, while sending the same token value in the session. The Token Interceptor works by comparing the token value sent from the HTTP parameters and the value set in the session (if they match, then the token is considered valid) so we are setting the same arbitrary value in the parameters and in the session.

```java
public class CreateActionTestWithStrutsTest extends StrutsTestCase {
    protected ActionProxy actionProxy;
    protected CreateAction action;

    public void test_path_mapping() {
        ActionMapping mapping = getActionMapping("/admin/posts/create.action");

        assertEquals("/admin/posts", mapping.getNamespace());
        assertEquals("create", mapping.getName());
    }

    public void test_execute_with_valid_parameters_returns_success() throws Exception {
        request.setParameter("post.title", "Test Title");
        request.setParameter("post.content", "Test Content");
        request.setParameter("struts.token.name", "token");
        request.setParameter("token", "mockTokenValue");

        this.actionProxy = getActionProxy("/admin/posts/create");
        actionProxy.getInvocation().getInvocationContext().withSession(new HashMap<>(Map.of("user_id", 1, "struts.tokens.token", "mockTokenValue")));

        this.action = (CreateAction) actionProxy.getAction();

        String result = actionProxy.execute();

        assertEquals(ActionSupport.SUCCESS, result);
    }

    public void test_execute_with_invalid_parameters_returns_input() throws Exception {
        request.setParameter("post.title", "");
        request.setParameter("post.content", "Test Content");
        request.setParameter("struts.token.name", "token");
        request.setParameter("token", "mockTokenValue");

        this.actionProxy = getActionProxy("/admin/posts/create");
        actionProxy.getInvocation().getInvocationContext().withSession(new HashMap<>(Map.of("struts.tokens.token", "mockTokenValue")));
        // We don't need authentication information because we do not reach the Action
        String result = actionProxy.execute();

        this.action = (CreateAction) actionProxy.getAction();

        assertEquals(1, action.getFieldErrors().size());
        assertEquals("Title is required", action.getFieldErrors().get("post.title").get(0));

        assertEquals(ActionSupport.INPUT, result);
        assertEquals(200, response.getStatus());
        assertEquals("/WEB-INF/content/admin/posts/new.jsp", response.getForwardedUrl());
    }
}
```