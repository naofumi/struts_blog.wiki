Here I will try to describe my interpretation of Object Oriented Programming, and how it influences the way I design software. Unfortunately, the way that Object Oriented Programming is often taught, does not necessarily match the way that I or many other programmers think about it. For a thorough discussion, I recommend this article which goes in depth on the [history of Object Oriented Programming](https://medium.com/javascript-scene/the-forgotten-history-of-oop-88d71b9b2d9f).

## What is Object Oriented Programming?

In my perspective, the most fundamental idea in Object Oriented Programming is Encapsulation. Encapsulation is the idea of ["Tell, don't Ask"](https://martinfowler.com/bliki/TellDontAsk.html), or in my interpretation, "Don't micromanage".

For example, if you want to fix your toothache, you go to the dentist. You ask your dentist to have a look, and they will give you their recommendation (either you need to pull your tooth out, or we can just drill a small hole it to remove the germs). You will then ask the dentist to do that. Instead of fixing the toothache yourself, you are just giving your dentist a minimal amount of information (that you have a toothache), and then you're letting them do whatever is necessary to fix it.

What you don't do is to buy a book on Dentistry, train yourself, buy tooth drilling equipment, and do it yourself. You also don't tell the Dentist what your tooth looks like, how they should fix it, how deep you should drill, etc. You expect the dentist to make these decisions and then act upon them.

In programming, the amount of logic that you need to write very quickly expands in size, and you need to figure out how to manage it. The idea of Object Oriented Programming is to create an object (the dentist) which has all the knowledge and expertise to perform certain tasks with minimal instruction. Just like how the only thing that a patient with a toothache needs to know is how to go to the dentist, the only thing that a programmer will need to know is how to call the object. With Object Oriented Programming, the programmer will no longer have to worry about what a tooth cavity looks like and how to fix it. All they need to know is where the dentist is.

In contrast, with the Procedural approach, the patient is responsible for managing the data. In the dentist example, the patient will use a function to examine what their teeth look like. With that information, the patient will have to call a function (passing in the examination data as arguments) that tells him how he should fix it. Then the patient will then choose and call a function to fix it in the appropriate way. Because Procedural Programming does not encapsulate the data together with the logic, a programmer will have to manage the flow of data and pass it through the various functions.

## Where is Object Oriented Programming used? Where is Procedural Programming used?

