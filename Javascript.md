# What is a Javascript Runtime Environment?
  A runtime environment is where your program will be executed. JavaScript code may be executed in one of two runtime environments:
1.	a browser’s runtime environment (like [Chrome](https://www.google.com/chrome/), or [Firefox](https://www.mozilla.org/en-US/firefox/))
2.	the Node runtime environment
In each of these environments, different data values and functions are available, and these differences help distinguish front-end applications from back-end applications.
•	Front-end JavaScript applications are executed in a browser’s runtime environment and have access to the window object.
•	Back-end JavaScript applications are executed in the Node runtime environment and have access to the file system, databases, and networks attached to the server.

# Is JavaScript Interpreted or Compiled ?

JavaScript is an interpreted language, and to understand this, it’s important to clarify the concepts of interpreters, compilers, and JIT (Just-In-Time) compilers:

•	**Interpreter**: An Interpreter directly executes instructions written in a programming or scripting language without previously converting them to an object code or machine code.

•	**Compiler**: A compiler takes an entire program and converts it into object code which is typically stored in a file. The object code is also referred as binary code and can be directly executed by the machine after linking. 

•	**JIT compiler**: A JIT compiler first converts the whole code to byte code and then uses the compiler at runtime to convert the code into machine-readable code. JIT compiler helps in faster execution.

•	console.log("Hello");
•	for(var i = 0;i<4;i++) {
•	    console.log(hello);
•	}


**Output**: We can see the interpreter behavior in the above code example, here first Hello is printed at the console and then an error is reported. This output strongly supports the fact that JavaScript is an interpreted language.

**Note** : JavaScript code is being executed line by line because of the parsing phase but the whole code is compiled at once to convert it to machine-readable code before execution. This shows that JavaScript is a Just-In-Time compiled language that uses an interpreter in its first phase.

# JavaScript Code Execution
JavaScript is a synchronous  and single-threaded language. To know behind the scene of how JavaScript code gets executed internally, we have to know something called Execution Context and its role in the execution of JavaScript code.

**Execution Context**: Everything in JavaScript is wrapped inside Execution Context, which is an abstract concept (can be treated as a container) that holds the whole information about the environment within which the current JavaScript code is being executed.
Now, an Execution Context has two components and JavaScript code gets executed in two phases.

•	**Memory Allocation Phase**: In this phase, all the functions and variables of the JavaScript code get stored as a key-value pair inside the memory component of the execution context. In the case of a function, JavaScript copied the whole function into the memory block but in the case of variables, it assigns undefined as a placeholder.

•	**Code Execution Phase**: In this phase, the JavaScript code is executed one line at a time inside the Code Component (also known as the Thread of execution) of Execution Context. 

# Closure in JavaScript
JavaScript closure is a feature that allows inner functions to access the outer scope of a function.

**Example 1:**
function Test() {
    let b = 1;
    function inner() {
        return b;
    }
    return inner;
}
let get_func_inner = Test();
 
console.log(get_func_inner()); // 1
console.log(get_func_inner());
console.log(get_func_inner());

**Example 2: **
function Test(outer_arg) {
 
    function inner(inner_arg) {
        return outer_arg + inner_arg;
    }
    return inner;
}
let get_func_inner = Test(5);
 
console.log(get_func_inner(4)); // 
console.log(get_func_inner(3));














