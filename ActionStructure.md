The way that Struts uses Actions to receive information from the HTTP request, and how it provides information to the view layer is very different from most MVC frameworks that we see today. As such, we must try to understand its design philosophy and intention. We must understand what its strengths are and design our application so that they are utilised. On the other hand, we must avoid trying to force Struts to use a pattern that may look more similar to common MVC frameworks, but that will undermine its benefits while exposing its weaknesses.

## Number of methods per Action

Although you can configure Actions to respond to different URLs with different methods, it is important not to take this too far. 

## What should Actions do?

From the official documentation... [Struts MVC in a Nutshell](https://struts.apache.org/core-developers/nutshell)

> When a request is received, the Controller invokes an Action class. The Action class examines or updates the application’s state by consulting the Model (or, preferably, an interface representing the Model). To transfer data between the Model and the View, properties can be placed on the Action class, or on a plain old JavaBean.
>
> Most often, the Model is represented as a graph of JavaBean objects. The Model should do the “heavy lifting”, and the Action will act as a “traffic cop” or adapter. The framework provides sophisticated, automatic type conversion to simplify transferring data between rich domain objects and text-only HTTP requests.

The role of an Action is a "traffic cop". The action doesn't actually do any real work. The Action just makes sure that traffic is smooth. The real work is left to the Model.

A similar concept is the ["Skinny Controller, Fat Model" idea](http://weblog.jamisbuck.org/2006/10/18/skinny-controller-fat-model) that was common on Ruby on Rails. Laravel developers also advocate for this approach, and is popular on web-MVC frameworks.

So in practice, what should an Action look like?

1. As a traffic cop, the Action will authorise certain users from accessing content while blocking others. The Action should do authentication and authorisation.
2. As a traffic cop, the Action will also prevent any incomplete data from entering the system. This is validation.
3. The Action should send _messages_ to the Models to examine or update data. Note the use of the work _message_. In accordance with the ["Tell, don't Ask"](https://www.martinfowler.com/bliki/TellDontAsk.html) principle, the Action should tell the Models what they want in brief terms. There should not be multiple statements where the Action is manipulating data from the Models.
4. The Action should then show the User the page that is appropriate for the current situation. In Struts, this is done by returning an appropriate string.

The Action, acting as a traffic cop, should be very brief when listing the above actions. Try to fit the above in 10-20 lines of code.

