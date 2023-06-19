## Summary

Struts provides various features for CRUD (Create, Read, Update, Delete). There is no single best practice that is promoted and instead there are many techniques that can be adopted.

For example, with Create and Update
1. You can directly receive the HTTP parameters in the setters defined in the Action, and use this to update your models.
2. You can expose a model as a getter in the Action, and then allow Struts to directly set values on the model using OGNL.
3. You can use [Model Driven Actions](https://struts.apache.org/core-developers/model-driven) which will directly access the Model in the Action.

You can also use the Prepare Interceptor and the Params Interceptor to tailor how you prepare the backing model before assigning values via OGNL.

As a result, I have struggled to understand what is the best practice for CRUD. Here I would like to discuss the various approaches, and show what I feel is the cleanest and simplest approach that also satisfies security concerns.


_to be continued_