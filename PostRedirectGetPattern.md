A common pattern in traditional web application is [Post/Redirect/Get](https://en.wikipedia.org/wiki/Post/Redirect/Get). However, a surprising number of developers do not understand this pattern, and inadvertently create navigation patterns that easily break with the use of the browser back button or the reload button.

Struts has a feature called [Action Chaining](https://struts.apache.org/core-developers/action-chaining.html) which unfortunately exacerbates this problem. The official document actively warns against this problem and prominently mentions that Action Chaining is not recommended. Nonetheless, we still see this in use in some applications.

> As a rule, Action Chaining is not recommended. First explore other options, such as the Redirect After Post technique.

Here, I will describe the Post/Redirect/Get pattern and demonstrate why this makes browser navigation better. I will also mention why this is typically not an issue with AJAX and SPA techniques, but even with these technologies, it is a good idea to understand this. The reason is that [HATEOAS](https://en.wikipedia.org/wiki/HATEOAS) and other common JSON API standards are designed under similar principles.

## Demo Actions

I the struts_blog application, I have prepared a form where Action Chaining is being used instead of Post/Redirect/Get (aka. Redirect After Post).

1. Log in
2. Go the the list of Posts
3. Click the "New Post" button
4. Enter the form and press the **"Submit with Chaining"** button instead of the regular "Submit" button

Compare the behaviour when you click the "Submit with Chaining" as above and that when you click the regular "Submit" button. In particular, note the differences in the URL and what happens when you use the browser reload button.

1. The URL for the regular submit will be like `http://localhost:8080/struts_blog/admin/posts/show.action?id=14`. On the other hand, when you click the "Submit with Chaining" button, will be like `http://localhost:8080/struts_blog/admin/posts/chained_create`. Note that the former URL is identical to when you accessed this item by clicking on the list of Posts (i.e. it is the URL that uniquely shows the contents of that specific Post. On the other hand the "Submit with Chaining" button is not specific to any Post.
2. When you click the reload button immediately after submitting the request, the behaviours are different. If you click reload after using the "Submit with Chaining" button, you will see a modal dialog with a warning pop up, and if you accept the warning and go ahead, you will create duplicates of the posted content (Safari, Firefox). Chrome actually does not even show the warning pop up, and so if the user clicks reload, they may create many duplicates without ever noticing any issue. On the other hand, if you had clicked the regular "Submit" button, reload would not have created duplicates.

Clearly, the regular "Submit" button provides a superior navigation experience.

## What are the differences in implementation

1. The regular "Submit" button uses the Post/Redirect/Get pattern. The `actions.admin.posts.CreateAction` Action is configured in the `struts.xml` file to redirect to the `show` action on `SUCCESS`.
2. On the other hand, the "Submit with Chaining" button implements Action Chaining. The `actions.admin.posts.ChainedCreateAction` Action which is used to process this request is configured in the `struts.xml` file to use Action Chaining.

In the former case, the browser is redirected after submission to a URL that simply displays the content. The browser was redirected after the server acknowledged receiving the submission, and from the browser's perspective, the last immediate action is no long submitting the form but just displaying the content. Clicking the browser reload button only repeatedly shows this page because the immediate page is dedicated to just displaying content. Nothing else happens.

In the latter case, the browser is not redirected. The content is shown as an immediate result of submitting the form data. The browser is in a state where the last performed action was submitting the form. Therefore pushing the browser reload button will repeatedly submit the form. The modal dialog is warning us of this, but most users will accept the dialog without reading it and as a result, we will get multiple submissions of the same content (and as described earlier, Chrome doesn't even show a warning).

## What happens when we are submitting the Form as AJAX

When we submit forms with AJAX, in general, the URL will not change (there are ways to make the URL change using special code, but the default browser behaviour is to not touch the URL). Therefore nothing will added to the browser history. Since the browser reload button is only concerned with the request for the whole window (not the AJAX request), a reload will simply reload the whole window without resubmitting the AJAX request.

## Other bad effects due to Action Chaining

We saw in the above example that when we use Action Chaining, the URL will not directly correspond to the content being displayed. You will typically introduce a dissonance between the URL and the content. This will again cause strange behaviour when the user navigates with the forward/back and reload buttons.

## Conclusion

Do not use Action Chaining. Struts does not recommend this. Neither Ruby on Rails nor Laravel have similar features. It is a bad idea.
