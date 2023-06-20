## Summary

1. There are several ways to guard agains XSS attacks.
2. However, they are not simple "turn it on and forget it" kind of solutions. You need to choose which one to use based on your requirements.
3. Furthermore, if you do not understand what is happening, you can **overdo it**. Specifically, you can run into a double-escape situation where, in the process of guarding against XSS attacks, your text gets accidentally garbled.

Here I want to discuss what each guard actually does, so that we can apply XSS protection without compromising the functionality of our web site.

## Solutions

### Escape HTML entities in the view

This is the most common solution. XSS attacks happen when the content includes JavaScript, and that JavaScript is run when it is displayed in the window. Escaping HTML entities prevents this from happening by escaping characters that have a special meaning so that they are treated as regular characters and not HTML.

For example, a script tag will be converted as follows and will no longer be interpreted as a script tag by the browser.

```html
<!-- before: This will run JavaScript when displayed in the window -->
<script>alert('say hello')</script>

<!-- after: This will NOT run JavaScript when displayed in the window -->
&lt;script&gt;alert('say hello')&lt;/script&gt;
```

Although this is a very safe solution, the downside is that you will not be able to format to stylise your text. You will not be able to show bold characters, for example.

Modern web frameworks will automatically apply HTML escaping in the view by default. However, the underlying old technology often will not. Be careful when using the old technologies instead of the newer ones.

**Java**
```jsp
<!-- Struts tags -->
<s:property value="%{'<script>alert('say hello')</script>'}" />
<!-- output to HTML -->
&lt;script&gt;alert('say hello')&lt;/script&gt;

<!-- Struts tags with HTML escaping explicitly disabled -->
<s:property value="%{'<script>alert('say hello')</script>'}" escapeHTML="false" />
<!-- output to HTML -->
<script>alert('say hello')</script>

<!-- JSP EL tags -->
${'<script>alert('say hello')</script>'}
<!-- output to HTML: JavaScript is run -->
<script>alert('say hello')</script>

<!-- JSP tags -->
<%= "<script>alert('say hello')</script>" %>
<!-- output to HTML: JavaScript is run -->
<script>alert('say hello')</script>
```

The same applies to PHP. PHP itself does not do HTML escaping by default while Laravel Blade views do.

Importantly, modern frontend frameworks like React and Vue work like the Struts tags, and will escape HTML by default unless explicitly disabled.

In conclusion, because most modern frontend technologies provide protection against XSS attacks by default, the preferred approach is to do it in the view. Importantly, when you are returning only JSON to the frontend to be consumed by a React or Vue application, you will generally not apply HTML escaping to the JSON values. You should leave that to the frontend framework to manage.

### HTML sanitising

Whereas the above HTML entity escaping approach works fine for most cases, sometimes you need to format user generated content. For example, you might want to highlight some text with a `<b>` tag. The above approach will escape even these simple tags, and so they will be unusable.

When you want to selectively enable some HTML tags while disabling dangerous ones, you need a more fine-grained approach. This is typically called HTML sanitising.

Because there are many ways that a malicious user could inject dangerous JavaScript into the content, HTML sanitisers are typically carefully designed.

1. They use a whitelist approach -- That is, only the tags (and HTML attributes) that are explicitly allowed, can pass through. This is in contrast to a blacklist approach where only the dangerous tags are disabled. Blacklisting is risky because there may be some ways to inject JavaScript that the HTML sanitiser author did not consider, and these would be inadvertently allowed.
2. They use a structural HTML parser -- Instead of rejecting the bad tags using something like a regular expression, good HTML sanitisers parse and analyse the HTML in the same way that a browser would. Regular expressions cannot fully understand the HTML and will tend to be leaky.

Since applying an HTML sanitiser is so much more work than simply escaping HTML from a computational perspective, you will use an HTML sanitiser only for the content that should allow formatting. This will be inserted directly into the HTML without escaping.

### HTML escaping before the content gets to the view

Another approach that is relatively rare is to escape the HTML before it gets to the view. Since you could display user generated content even before going through an Action (as is the case when you have a validation error), the escaping should happen immediately after the HTTP parameters have been received.

The problem with this approach is that with modern frameworks, the content will be HTML escaped in the view by default. With this approach, you will have to explicitly disable HTML escaping in the view. Otherwise HTML escaping will be applied twice, and you will see garbled characters.


## Example

The seed data set in `struts_blog.daos.PostDao#seedFreshData()` creates a Post that has a Javascript <script> tag embedded. If XSS protection is insufficient, displaying a page with this content will display a modal dialog. If XSS protection is available, the modal dialog will not display.

Go to the list of Posts and show the details of the first item. I have provided buttons to switch between various HTML escaping/sanitisation methods so that you can see the effects of each.