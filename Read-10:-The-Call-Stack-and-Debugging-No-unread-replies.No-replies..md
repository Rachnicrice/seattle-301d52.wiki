The Call Stack According to MDN:

- A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc ~ MDN

HOW THE CALL STACK WORKS-
1. When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function
2. Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
3. When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing
4. If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.


JS Error Messages & Debugging:

- Reference errors occur when you have undefined variables or functions
- Syntax errors occur when you have something that cannot be parsed in terms of syntax
- Range errors occur when try to manipulate an object with some kind of length and give it an invalid length 
- Type errors show up when the types (number, string and so on) you are trying to use or access are incompatible