# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, the definition of a function is "a set of statements that performs a task or calculates a value". Another way to think about functions is that they reduce the amount of times a programmer has to repeat themselves. Functions do this by giving a line of code that can be referred to whenever a programmer would otherwise need to rewrite the same code.

You can think of a function like a production factory. Production factories are usually set out to produce one type of product, and output said product into the world. They have specialised machines inside them to make this product as efficiently and as accurate as possible every single time. Food production factories have massive scale ovens or stoves, technological factories have automated machinery to produce items such as laptops or motherboards the same every time. Functions have statements that allow us to output products that we can then use for anything we might need.


Here is an example of some of the syntax for a function:

```js
const arrowFunctionName = (parameters) => {
// function body here
};
```
* To go from the top, we declare our function by using "const", as declaring with "const" makes it so our function's code can never be changed outside of this declaration. 

* Next, we have our function's name. This name can be anything, but usually relates to what we want our function to output or "return" later on. A "return statement" is one way to get an output from a function. If we put "return" and then whatever we might want to output (usually data types), our output becomes that statement following "return".

* Following the equal sign, we have our parameters. The parameters can be named anything but follow the same logic as the function's name. Our parameters describe the input for the function, like the type of data (e.g number, string). Not every function needs parameters, and some functions can output even without input from the parameters.

* After the parenthesis, we have an arrow and then the body of our function inside of our curly brackets. The usage of an arrow before our function body shows that this is the declaration of an arrow function, a type of function that was introduced in ES6 during 2015. Before then, functions were declared using "function" instead with no arrow. 

* Finally after the arrow, we have our curly brackets. As mentioned before, the function body is between the curly brackets. The function body or also known as the code block can hold as many statements, data types and even other functions as you might need for this function.

To refer to our function and get an output from it, we would then need to "call" or "invoke" it. This is done by simply putting: 

```js
arrowFunctionName([parameters]);
```
As mentioned previously, functions do not also need parameters as it depends on the function you are invoking. In this example, we have brackets around "parameters" but that is just to show that it is an example of what to do. An actual call for a function would look more like this:

```js
arrowFunctionName(123);
```

