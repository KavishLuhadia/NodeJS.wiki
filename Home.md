Agenda

Understand NodeJS.
Setup, write and execute code in Node.js.
Understand and use module system in Node.js
Code Organization, exports and imports
Starting  webserver using Node.js
Writing  command line utility

What is Node.js ?

It is a JavaScript run time built on Chrome V8 JavaScript engine.
Lets understand this :- 
Origin of JavaScript -- JavaScript created to achieve dynamic functionality in the browser. HTML/CSS are essentially static. We load  page we are going to get the same view.

So creators of JS need to do ?

Design a language --> designing the syntax
Build something that runs it  --> Created JS Engine. We give JS file to that engine and the engine executes command written in the file. They build the JS Engine in the browser.
This Runtime cant run the isolation. It needs some type of context. Developer who is writing JS code for the browser need to do something with the page that gets loaded on the browser. They need to add DOM element, remove element, add some interactivity, they need to work on the page that is rendered. They need access to the page/context that is running. The context here is the DOM in case of web browser (which represents the page). Once they have access to DOM they can manipulate the page. Different browser has different runtime engine. Some browser are slow because there JS runtime engine is not optimized. 

Chrome JS runtime engine is known is V8 engine. 

Here context is kind of fixed.V8 always running in chrome browser and it has access to only one context --> DOM, the page that gets loaded on the browser. Chrome browser can only load web pages. We cant access any other thing from V8 engine lets say File system, processes running on systems etc. 

How about if we take out V8 engine from Chrome browser and have it run on like an OS like other programming platform (C, Java) which has access to the OS API's. So, the V8 engine is taken out of chrome browser and it is provided a different context called the NodeJS Context  and have Node JS context provided access to Networking API's, File system etc. Node JS is a runtime which is leveraging V8 engine available in chrome but provide access to richer API's. Now our JS code can have access to all the API's.
Access to system resources
Memory, File system, I/O, network  and more.

Install NodeJS using NVM. 

Why -> when we need to work on different people code and they have certain compatibility issue with the new version of node then we need to switch between different version of node (Install and Uninstall).

Using Node REPL => Provided a prompt, type something on the prompt , evaluate the result, print it and show the prompt again.
Read, Evaluate, Print, Loop

Start Node REPL --> Command Prompt write node. We can execute any JS expression (multiline command also using curly brace). To get out of the prompt press Ctrl +C twice or write .ext.
REPL remember everything we do in session. Once we get out the prompt values of variable is flushed. 


Running a single Node.js file
1. Create a .js file lets say first.js 
2. Run command 
     node first.js

Node Modules :-
Every JS file is a module in itself. 

Running multiple files together 

This is done by using a specific function called require. We need to give relative path of file in require function. JS interpreter executed the one that is required when the require function is called and then it is going to execute the next. 

In node module, every module is encapsulated by default. Any variables, functions don't get carried over. So, if we want to call the function  of file from another file, we wont be able to do it. (even-though file is already part of require)
How to make this work then ? ==> By using "exports". 

Anything we want to take outside of module and access in another module we need to export it.
Syntax --> module.exports = <whateven we want to export>, if we want add function to be exported out and then in the module where we need it we need  create a variable that holds the return of require.

