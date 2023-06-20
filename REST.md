## Summary

REST stands for Representational State Transfer. [Wikipedia](https://en.wikipedia.org/wiki/Representational_state_transfer) defines it like this

> The term representational state transfer was introduced and defined in 2000 by computer scientist [Roy Fielding](https://en.wikipedia.org/wiki/Roy_Fielding) in his doctoral dissertation. It means that a server will respond with the representation of a resource (today, it will most often be an [HTML](https://en.wikipedia.org/wiki/HTML), XML or JSON document) and that resource will contain hypermedia links that can be followed to make the state of the system change. Any such request will in turn receive the representation of a resource, and so on.

Importantly, REST is not about a JSON API. It describes any resource, be it an HTML page, XML, JSON or whatever. It could be about a PDF for example.

When designing the URLs and the Controllers (Actions) for a web application, I find that thinking in terms of resources provide a good template. By allowing us to be restricted by this template, by following the guidelines of REST, it allows me to design applications with predictable structures and to limit the number of variations that I would need. Because of this, it makes it easier to code and reuse code. It also makes it easier to understand other people's code.

## How Ruby on Rails implements REST

Ruby on Rails was an early adopter of the REST principle and [designed its default routes based on this idea](https://guides.rubyonrails.org/routing.html#resource-routing-the-rails-default}.

The basic idea is that you have a `Resource` which is a Noun. You design you web application as a series of actions (verbs) on these `Resources`. However, the restriction is that, as best as you can, you only use [7 verbs](https://guides.rubyonrails.org/routing.html#crud-verbs-and-actions). In Rails, the verbs are typically `index`, `new`, `create`, `show`, `edit`, and `delete`. In other words, they are CRUD (Create, Read, Update, Delete) plus the forms used before the Create and Update actions.

A huge benefit of structuring your application so that it is a collection of nouns, and the 7 verbs that manipulate these nouns, is that your controllers will start to look almost exactly the same. Each of these 7 verbs correspond to a specific action, but since they are basically the same CRUD operations, they are very similar. An `index` for one noun will be very similar to an `index` of another. The same goes for `new`, `create` and all the other verbs. In other words, if you become proficient with how to write actions for each of the 7 verbs, it just becomes a matter of applying them to different nouns. All your controllers will be slight variations of a regular theme.

You will only very rarely find yourself wondering how to write an action for a `start_trip` action. You will instead be working on a `Trip` resource and merely `creating` a new one. The action code will look just the same as writing a `create` action for a `Post` or a `User`.

Laravel takes a similar approach, and its creator, Taylor Otwell has mentioned that he basically follows the Rails approach.

Although Struts does not provide any defaults for how to organise Actions, I believe that the guidelines above will apply just as well to Struts applications.

Just to reiterate, REST is not just about JSON APIs. REST is an architectural pattern that applies to how the whole Internet is designed. It is a very broad concept.

> Representational state transfer (REST) is a software architectural style that was created to guide the design and development of the architecture for the World Wide Web.