I find testing databases to be an interesting topic. 

Ruby on Rails strongly couples the framework with the database and has a testing framework that is highly optimised for this structure. Laravel also has good support for integrating databases into testing, although I personally find it more difficult to configure. 

On the other hand, Java frameworks de-couple frameworks from the database. Their testing support reflects this, and I find it complicated to set up a system where you test your code and the database together.

In the current project, I will first show how to write tests that are integrated with the test. This situation is more similar to how the application actually works, and so I believe it is easier to understand. Then I will show how to mock out database access, thereby detaching the system from the database while testing. I that that this is the more common situation with Java.

## Decoupling of the database in Java

Java is commonly used in finance and business. The corporate database is often a big and expensive Oracle machine that manages a huge amount of data about the business. The idea of building a separate database from scratch for each application is uncommon, and you have to integrate with a pre-existing schema that was build far before your application was created.

In these scenarios, the application will not control the database. In fact, during development, you may not even have a database on your local machine. The common database will be located on a separate server on the network, and you will have to access it through the network.

This situation makes it challenging to closely integrate the database with your application. I believe that this is the reason we often decouple databases in Java application.

## What does decoupling the database mean?

First of all, it means that you may not have your own database that is dedicated to testing.