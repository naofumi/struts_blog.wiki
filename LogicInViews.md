It is generally recommended to reduce logic in your views (JSP files). However, it is often not possible to completely eliminate view logic. So the question is, why should we reduce logic in views and when is it acceptable?

## My thoughts on logic in views

I have two reasons for avoiding logic in views.

1. Code in the views tends to be "terminal". What I mean is that it's generally difficult to write reusable code in the view. For example, you can define functions inside JSP files (although this is clunky), but you cannot access those functions from different JSP files. Any functions that you write cannot be reused by other parts of the application. Functions defined inside JSP files are at a dead end.
2. Testing the logic in the views is difficult. Struts does have a way to render JSP files in your tests but it is complex. If you had written the logic in a simple Java class (or even the Action itself), testing would be much more straightforward.

These two reasons should generally be sufficient to dissuade you from unnecessarily putting logic in your views. There are times however when writing logic in the views is acceptable (although I would still recommend you to consider keeping it out if you can).

## If you are using a JavaScript library like React

React is actually designed to solve the problem of reusable view code. React dynamically generates HTML using JavaScript, and so the code that you write is simple JavaScript without the limitations of a templating system like JSP. You can use JavaScript functions and classes, and you can even use modules to organise your code. There are many ways to reuse code in React and so it is OK to write logic in your React views. So my recommendation is that if you are using something like React, then it is OK to write view logic in your views. 

However, if you need to duplicate the logic in the backend, consider moving it there. Instead of maintaining the same logic written in JavaScript for the frontend and Java for the backend, see if you can consolidate it in the backend and manage it in one place. Aim to make it so that when the logic needs to change, you only have to change it in a single location. 

The presence of a lot of logic typically indicates that there is a lot of data. In this case, the problem is not only about synchronising code, but also the data. Data is dynamic in nature so synchronising this between the frontend and the backend is much more of a headache than code. If you don't need the data _per se_, but only need a simple derived conclusion, then it will typically be easier to keep both the data and the logic in the backend only. In this case, you will only communicate the conclusion to the frontend.

The frontend will always be more ephemeral than the backend. Unless there is a strong reason (like you actively want to keep stuff out of the backend), the backend is the place to keep logic and data if you need to keep it in one place.

So my recommendation is, although React does allow you to put more logic in the frontend, it is still prudent to keep as much in the backend as possible. Use logic in the frontend to the extent that it is essential to create a great user experience. If it doesn't really help you with that, then move the logic (and data) to the backend.

## If the logic is simple

If the logic is simple enough that you can be confident of it without writing any tests, then having that logic in your view is not a problem. If you think you need tests however, then consider extracting that logic out of the view and into a testable Java class.

## If you will never reuse the logic

If you plan to reuse the logic, put it in a simple Java class. If not (and if it is simple), then you can put it in your views.

## If the logic is part of a reusable JSP include file

If the logic is strongly bound to a reusable JSP include file, then it might be OK to put that logic into the view since the include file provides you with reusability.