## Summary

Web application frameworks often ship with a library that assists testing. For example, the official guide for Ruby on Rails has a [section devoted to testing](https://guides.rubyonrails.org/testing.html) and the framework provides several test cases which provide the test harnesses for testing various aspects of the application. Laravel also has various test cases, for example you can run HTTP tests using [`Tests\TestCase`](https://laravel.com/docs/10.x/http-tests) which is provided by the framework.

These test cases allow you to provide a more elaborate test harness than what is provided by the base testing library alone. The base testing library is sufficient to unit test specific classes and methods, but these test harnesses allow you to simulate how an HTTP request hits the router, goes to the controller, calls the database, etc. They allow you to run tests that integrate different parts of the system, and run them together.

Struts provides a similar library through [struts2-junit-plugin](https://struts.apache.org/plugins/junit/). Here I would like to show some of the ways you can use this to test various facets of your application.