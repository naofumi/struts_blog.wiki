It is often said that you should write code for humans and not computers. 

Computers do not directly read the code that you write, but instead compile it to machine language. Therefore if the intention was simply to run applications, we should all be writing in machine language for maximum efficiency. Instead, we write code in Java, PHP or Ruby. The only reason we do this is because humans need to understand it.

Coding is therefore about human to human communication.

## Organise your code like a book

If you open a book and you look at the table of contents, you will see how the content is organised. The book will be divided into chapters, each with multiple sections. You may even have sub-sections. I think that code should have the same structure.

When you read an Action, it should read like the top-level chapters of a book. It may start with a preface or introduction, then go into the meat of the book, and end with a summary. Everybody expects a book to have the same structure. You will never find a book that has the introduction at the end, or the summary in the middle. There are common expectations of how a book should be structured and organised. If you deviate from this, you are just going to confuse the reader.

The code inside an Action should look like a list of the chapters in a book. It should be high-level and it should not be concerned with minute details. It should never be like a paragraph, but like a short phrase at most.

Inside your Domain Models, then you can write your paragraphs (methods). You can write the details of your code. Again however, make sure that your paragraphs (methods) are not too long. Also, avoid combining too many topics into a single paragraph (method). Try to keep each paragraph (method) focused on a single topic.

Your code is meant for humans to read. Therefore, you must put in as much care as you would if you were writing a book. You must consider how easy it is for the reader to grasp the information. Yes, the most important thing is that the code works. However, the readability of your code is almost just as important, because this is necessary to ensure that your code will continue to work in the long-term, even after many people have added their revisions. If these people have to guess how your code works because it was badly written, then they are much more likely to introduce bugs. Make your code easy to understand so that future bugs will be prevented.