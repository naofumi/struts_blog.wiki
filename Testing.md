<iframe width="560" height="315" src="https://www.youtube.com/embed/6He25rgnryA?start=395" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

![Testing an Engine](https://icat.in/images/facilities/4/big-2.jpg)

This is an image of an [Engine Test Cell](https://icat.in/testlabs/engine-test-lab). Engines are taken out of cars and rigorously tested. This is similar to how code is tested. You have to take code out from the application, put it in a harness, strictly control the inputs and monitor the outputs.

## Big picture

In automated testing, you either test each single component, or test a system of components. Applied to an application created using the Struts framework, you do either of the following.

1. You test each Action, each Model, each Dao in isolation from each other. I the case where there are dependencies (for example, an Action needs to use a Dao to get information from the database), you use Mocks/Stubs. Importantly, you will not test the Interceptors and the Actions together.
2. You test dependent models in combination with each other. For example, you may test the Interceptor and Action together. Since Struts XML validations are run through the Interceptor, you may need this kind of test for testing your validations.

The former type of testing (often called Unit testing) is simpler to set up, and only requires the JUnit testing library in combination with a Mocking library like Mockito. Note that this approach requires that your application can be split up into small "units". The "Dependency Injection" technique facilitates this design.

The latter type of testing requires more complex libraries to Mock the behaviour of the web server, including the Request and Session objects. The Struts framework provides the `struts2-junit-plugin` for this.

Whereas "omakase" (batteries included) frameworks like Ruby on Rails or Laravel tend to emphasise the latter type of testing and have well documented libraries and techniques for this, in my opinion, Java frameworks tend to focus on the former, Unit test style. In fact, the design of Struts2 is clearly optimised for the Unit test style, and it is very easy to test Actions in isolation.

## What should you test?

These are the things that I watch out for during testing.

1. Has a recent change in my code caused a previous feature to fail? Do I have a regression?
2. Will it work?
3. Have I covered the edge-cases of my code? Am I confident that it will work under the multiple scenarios that we have identified.

For the first case, I generally do a "Happy path" test that goes through the full system. An End-to-End (E2E) test like Playwright or Cypress is good for this.

For the second and third cases, going through all the possible permutations with an E2E system is cumbersome and slow. It is often a better idea to check each conditional branch close to where that conditional exists. Unit tests are very good here.

The "Logic" in your code mostly involves the second and third cases. Therefore, I find it important to put the "Logic" of your code in a place where it is easy to test. This typically means keeping it out of your views and actions, and putting in simple plain Java objects (POJO) as opposed to "framework" objects that have a lot going on behind the scenes. In the case of Struts, the Actions are actually very simple and close to POJOs. Therefore, the impetus is to keep logic out of your views.

## Considerations for testing Struts applications

### Keep logic out of the JSP views as much as possible

Testing JSP is hard. In most cases, you will use a full E2E test system like [Playwright](https://playwright.dev) or [Cypress](https://www.cypress.io) to do this. These automate a browser which interacts with your application running on a server. Although these are powerful tools, they can be cumbersome to use for testing during development.

Therefore, try to keep your logic out of your views as much as possible. Instead, put it in your Actions or the Java Bean objects that are associated with your Actions.

### Only test the minimum necessary with the struts2-junit-plugin

You cannot test your whole application with Unit testing alone. In some cases, you will need to use the `struts2-junit-plugin` to test how the framework interacts with your code. Try to keep this minimum. For example, try to restrict such tests for the following cases only.

1. You need to test XML-based validations.
2. You need to test whether an Interceptor is working or not.
3. You need to test how the Action result values (like SUCCESS) are being translated to responses (like redirects).

### Keeping your code easy to test

The key is to minimise dependencies. To test your code in isolation (Unit testing), you will use Mocks and Stubs. There are two consideration when using these.

1. You should be able to inject Mocks and Stubs as necessary -- Dependency Injection
2. The creation of these Mocks and Stubs should be simple. Ideally, you want to be able to use simple Arrays, Maps or JavaBeans.

If your code does not use Dependency Injection for key dependencies, your code will become hard to test. Refactor to use Dependency Injection.

If you Action directly refers to Java Servlets and uses thing like `ActionContext` or `ServletActionContext`, these are difficult to Mock and will require the use of `struts2-junit-plugin` or more complicated techniques. Avoid this.

