It is generally recommended to reduce logic in your views (JSP files). However, it is often not possible to completely eliminate view logic. So the question is, why should we reduce logic in views and when is it acceptable?

## My thoughts on logic in views

I have two reasons for avoiding logic in views.

1. Code in the views tends to be "terminal". What I mean is that it's generally difficult to write reusable view code. For example, you can define functions inside JSP files, but you cannot access those functions from different JSP files.
2. Testing the logic in the views is difficult. Struts does have a way to render JSP files in your tests. However, it would much easier to test the same logic if it was contained in a simple Java class.

Based on these two reasons, I can discuss when writing logic in the views is acceptable.

## If you are using a JavaScript library like React

React is actually designed to solve the problem of reusable view code. There are many ways to reuse code in React and so it is OK to write logic in your React views. However, you will not be able to share that code with the Java since it will be written in JavaScript.

So my recommendation is that if you are using something like React, then you can write view logic in your views. However, if you need to have similar logic in the backend, consider putting that there. The presence of a lot of logic typically indicates that there is a lot of data too. Synchronising the data between your React Frontend and your Java Backend is frequently the cause of headaches.

Note that React is also easy to test so it's OK to write complex logic.

## If the logic is simple

If the logic is simple enough that you can be confident of it without writing any tests, then having that logic in your view is not a problem. If you think you need tests however, then consider extracting that logic out of the view and into a testable Java class.

## If you will never reuse the logic

If you plan to reuse the logic, put it in a simple Java class. If not (and if it is simple), then you can put it in your views.

## If the logic is part of a reusable JSP include file

If the logic is strongly bound to a reusable JSP include file, then it might be OK to put that logic into the view since the include file provides you with reusability.