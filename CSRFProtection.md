## Summary

[CSRF (Cross Site Request Forgery)](https://en.wikipedia.org/wiki/Cross-site_request_forgery) is an attack that takes advantage of the fact that cookie based authentication will be automatically performed regardless of the origin of the request. Typically, the attacker will lure the victim to a website that is under the attackers control. On that website, the victim will unknowingly send a request to the target website that will perform a damaging action, for example changing the password (this can happen automatically using JavaScript). Even though the victim may not even know that a request was sent to the target website, because cookie based authentication automatically happens behind the scenes, the attack will succeed and the password will be changed.

This is a major issue with cookie based authentication in general. We should be aware that in most Java server implementations, sessions are implemented using cookies and therefore they are susceptible to CSRF attacks.

Fortunately, CSRF prevention techniques are well known. Using CSRF protection tokens are the standard way to do this, and such features are available for major frameworks (some newer frameworks may rely on CORS and Same-site protection).

In the case of Struts, the CSRF protection that is provided in the package is the [Token Interceptor](https://struts.apache.org/core-developers/token-interceptor). Although advertised mainly as a mechanism to prevent double submissions, the Token Interceptor also provides protection against CSRF attacks.

CSRF protection should be rigorously implemented for actions that change important information. In general, POST requests need CSRF protection whereas GET requests should not. In general, the application should be designed so that GET requests should not change the system state. Therefore protecting GET requests should not be necessary. POST requests may change the application state so these need CSRF protection.

## Conclusion

Implement the [Token Interceptor](https://struts.apache.org/core-developers/token-interceptor) in actions that change the state in the application. Provide the [token tag](https://struts.apache.org/tag-developers/token-tag) in the forms that will send requests to these actions.

