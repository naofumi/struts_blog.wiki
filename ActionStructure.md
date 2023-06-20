The way that Struts uses Actions to receive information from the HTTP request, and how it provides information to the view layer, is very different from most MVC frameworks that we see today. As such, we must try to understand its design philosophy and intention. We must understand what its strengths are and design our application so that they are utilised. On the other hand, we must avoid trying to force Struts to use a pattern that may look more similar to common MVC frameworks, but that will undermine its benefits while exposing its weaknesses.

## Number of methods per Action

Although you can configure Actions to respond to different URLs with different methods, it is important not to take this too far. The [official documentation](https://struts.apache.org/core-developers/action-configuration) puts it this way.

> Sometimes, developers like to create more than one entry point to an Action. For example, in the case of a data-access Action, a developer might want separate entry-points for create, retrieve, update, and delete. A different entry point can be specified by the method attribute.

Clearly, a single entry point for each Action is the normal preference. Although it is possible to have multiple entry points per action, we should not treat it like Ruby on Rails or Laravel Controllers where this is the norm with a single entry point being the exception.

The [official documentation](https://struts.apache.org/core-developers/action-configuration) provides many options for calling multiple entry points (methods) on a single Action. However, we should keep in mind that whereas Ruby on Rails or Laravel Controller actions share nothing with other actions on the same Controller, Struts Actions share the whole set of getters and setters. Special care needs to be taken to ensure that there will be no issue with this, even as the application grows in future development. I think it would just be simpler to separate the Action classes and not have to worry about this.

In conclusion, **do not write Struts Actions like you would write Ruby on Rails/Laravel/Java Spring controllers**. Do not make heavy use of multiple entry point Actions. This is not how Struts was designed, and you will likely inflict yourself a lot of pain if you go this route.

## What should Actions do?

From the official documentation... [Struts MVC in a Nutshell](https://struts.apache.org/core-developers/nutshell)

> When a request is received, the Controller invokes an Action class. The Action class examines or updates the application’s state by consulting the Model (or, preferably, an interface representing the Model). To transfer data between the Model and the View, properties can be placed on the Action class, or on a plain old JavaBean.
>
> Most often, the Model is represented as a graph of JavaBean objects. The Model should do the “heavy lifting”, and the Action will act as a “traffic cop” or adapter. The framework provides sophisticated, automatic type conversion to simplify transferring data between rich domain objects and text-only HTTP requests.

The role of an Action is a "traffic cop". The action doesn't actually do any real work. The Action just makes sure that traffic is smooth. The real work is left to the Model.

A similar concept is the ["Skinny Controller, Fat Model" idea](http://weblog.jamisbuck.org/2006/10/18/skinny-controller-fat-model) that was common on Ruby on Rails. Laravel developers also advocate for this approach, and is popular on web-MVC frameworks.

So in practice, what should an Action do?

1. As a traffic cop, the Action will authorise certain users from accessing content while blocking others. The Action should do authentication and authorisation.
2. As a traffic cop, the Action will also prevent any incomplete data from entering the system. This is validation.
3. The Action should send _messages_ to the Models to examine or update data. Note the use of the work _message_. In accordance with the ["Tell, don't Ask"](https://www.martinfowler.com/bliki/TellDontAsk.html) principle, the Action should tell the Models what they want in brief terms. There should not be multiple statements where the Action is manipulating data from the Models.
4. The Action should then show the User the page that is appropriate for the current situation. In Struts, this is done by returning an appropriate string.

The Action, acting as a traffic cop, should be very brief when listing the above actions. Try to fit the above in 10-20 lines of code.

## A discussion of Services

It is very common to use what are called "Services" in application code. In the strict sense, [a Service layer](https://martinfowler.com/eaaCatalog/serviceLayer.html) is useful when you have multiple clients for your application and you need to de-duplicate the client interaction logic. However, the reality is that [Services are often over-used](https://martinfowler.com/bliki/AnemicDomainModel.html) with the result that the Domain Models are "little more than bags of getters and setters".

The difference between a Service and a Domain Model is in whether or not they store data. Services are typically designed to not hold data whereas Domain Models do. Hence Services are often called "Stateless". Services may have temporary instance variable, but persisting the data to the database or session is wrong and contradicts the name "Service". The way that I like to think of it is -- Services serve mostly as a namespace to categorise functions. Because the essence of objected-oriented programming is the co-location of data and logic, it could be said that overuse of Services may strip you of the benefits of using an object-oriented language. In fact, the desire to not use object-oriented design and to instead use a procedural design, may indeed be the driver for the use of a Service layer.

>  Indeed often these models come with design rules that say that you are not to put any domain logic in the the domain objects. Instead there are a set of service objects which capture all the domain logic, carrying out all the computation and updating the model objects with the results. These services live on top of the domain model and use the domain model for data.

In reality, the use of a Service layer usually occurs when there is too much code in the Action (Controller), and the developer simply wants to put the code somewhere else. They want to keep their Actions simple, so the code simply has to go somewhere else. Controllers describe a stepwise workflow and are typically written by sequentially calling functions. This is typical procedural programming. Therefore, instead of converting this logic into object-oriented design and pushing the logic into Domain Models, it is mentally less effort to simply extracting the code as is into the Service layer -- the Service layer also being procedural. The Domain Model approach will require you to convert procedural code to object-oriented.

I would personally advocate for trying out both the Domain Model approach and the Service approach and comparing the two. At the very least, it's a good idea to practice converting procedural code into Domain Models. Both object-oriented and procedural designs have their place and, the difficulty is that the controller is the place where these intersect. Very often, writing the actual code is the only way to arrive at an informed opinion. Different people will choose different approaches and although I typically prefer the Domain Model approach, different teams will have varying ideas.

## The benefits of Struts Action structure

In my opinion, the wonderful thing about Struts Actions is that they are basically just plain Java objects. You typically inherit from the `ActionSupport` class, but even this is optional.

The only things that a Struts Action has to implement are

1. Setters to receive HTTP request parameters
2. A method to execute the action (typically named `execute()`)
3. Getters to provide dynamic content to the view layer (i.e. JSP files)

Because the Actions are so simple, they are very easy to test. You just put send in some data through the setters, execute the method, and read from the getters. That's all you need for testing and it couldn't be simpler. 

This is not the case with Ruby on Rails and Laravel. In these frameworks, you have to use a specialised test harness (your test classes have to inherit from a special class) that will provide you with complex mocks that you must use to execute your Actions (Controllers). This is because these frameworks couple the Controller with the Request object and other parts of the framework. Struts takes the opposite approach. It has intentionally made the Action object de-coupled from all the rest.

Unfortunately, it is all too easy to introduce dependencies that will couple the Struts Action to the framework. The use of HttpServletRequest, ActionContext, and ServletActionContext related classes inside your Action is enough to do this, and will make the simple approach to testing that I have described very difficult to do. You will essentially eliminate the benefits of the Struts approach, and make testing as complicated as with Ruby on Rails and Laravel. What's worse is that Struts does not have the complicated test harnesses that these frameworks developed to compensate for the heavy dependencies. You get the worst of both worlds.

If you need to access more information about the HTTP request, do not access it directly call the above classes inside your Action code. This will inadvertently tightly couple it to the Request and the framework Instead, you should use Interceptors to inject that information for you. If you don't want to go through the trouble of doing this, then just try to find another way of achieving your objective. Struts is a mature framework and it should be able to handle the majority of tasks that a web application needs.

