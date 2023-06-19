## Summary

1. There are several ways to guard agains XSS attacks.
2. However, they are not simple "turn it on and forget it" kind of solutions. You need to choose which one to use based on your requirements.
3. Furthermore, if you do not understand what is happening, you can **overdo it**. Specifically, you can run into a double-escape situation where, in the process of guarding against XSS attacks, your text gets accidentally garbled.

Here I want to discuss what each guard actually does, so that we can apply XSS protection without compromising the functionality of our web site.

## Example

The seed data set in `struts_blog.daos.PostDao#seedFreshData()` creates a Post that has a Javascript <script> tag embedded. If XSS protection is insufficient, displaying a page with this content will display a modal dialog. If XSS protection is available, the modal dialog will not display.

Go to the list of Posts and show the details of the first item. I have provided buttons to switch between various HTML escaping/sanitisation methods so that you can see the effects of each.