## Summary

1. There are several ways to guard agains XSS attacks.
2. However, they are not simple "turn it on and forget it" kind of solutions. You need to choose which one to use based on your requirements.
3. Furthermore, if you do not understand what is happening, you can **overdo it**. Specifically, you can run into a double-escape situation where, in the process of guarding against XSS attacks, your text gets accidentally garbled.
4. Here I want to discuss what each guard actually does, so that we can apply XSS protection without compromising the functionality of our web site.

_to be continued_