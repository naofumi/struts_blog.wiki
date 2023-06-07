A common pattern in traditional web application is [Post/Redirect/Get](https://en.wikipedia.org/wiki/Post/Redirect/Get). However, a surprising number of developers do not understand this pattern, and inadvertently create navigation patterns that easily break with the use of the browser back button or the reload button.

Struts has a feature called [Action Chaining](https://struts.apache.org/core-developers/action-chaining.html) which unfortunately exacerbates this problem. The official document actively warns against this problem and prominently mentions that Action Chaining is not recommended. Nonetheless, we still see this in use in some applications.

> As a rule, Action Chaining is not recommended. First explore other options, such as the Redirect After Post technique.

Here, I will describe the Post/Redirect/Get pattern and demonstrate why this makes browser navigation better. I will also mention why this is typically not an issue with AJAX and SPA techniques, but even with these technologies, it is a good idea to understand this. The reason is that [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) and other common JSON API standards are designed under similar principles.

