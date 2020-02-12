[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 02 Reading: Classes, Inheritance, Functional Programming
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-02/DISCUSSION.html))

## Functional Programming

- __Pure Functions__ are single purpose functions, receive one input and export one output
- They can never mutate data, produce no side effects and can be easily reused

- __Higher Order Functions__ they operates on other functions and can take in a function as input, or return one as output

- __Immutable State__ is an object whose state cannot be modified after it is created ([source](https://en.wikipedia.org/wiki/Immutable_object))

## Objects and Inheritance

- __Prototype-based inheritance__ when methods or properties are attached to object’s prototype they become available for use on that object and its descendants

- Class and extend keywords still use PBI but it's streamlined, re: "Syntactic Sugar"

- function() becomes class {}, call() becomes extends

## Error Messages in Testing

- Use these tools in your error messages
  - a timestamp so that a timeline of the error can be made
  - a message about the problem that occurred
  - a message about the cause of the problem
  - a consistent format (so that it can be parsed and searched)
  - a severity level (low, med high) or (0 - 10)

- For Example, ([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-02/DISCUSSION.html))
```javascript
// creating a smart error
class Bug extends Error {
  constructor({problem, cause, level=0, timestamp=new Date().toISOString()}){
    super(`__ERROR__ ${problem}: ${cause} (LEVEL ${level}) (TIMESTAMP ${timestamp})`)
    this.problem = problem
    this.cause = cause
    this.level = level
    this.timestamp = timestamp
  }
}
let error = new Bug({problem: 'cannot create user', cause: 'requires password'})
```

## Reading Errors ([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-02/DISCUSSION.html))

- Error: generic error
- ReferenceError: an attempt was made to access a variable that is not defined
- SyntaxError: the javascript is not valid
- TypeError: a provided argument was no the allowable type
- SystemError: a Node.js error that occurs when a system error has occurred
  - System Errors Specifically
    - EACCESS - an attempt to access a file without the right permissions
    - EADDRINUSE - an attempt to start a server on a PORT that is already in use
    - ECONNREFUSED - a connection was deliberately refused by the target machine
    - ECONNRESET - a connection was forcibly closed by a peer
    - EEXIST - a file exists and the attempted action required that it didn’t
    - EISDIR - an action expected to act on a file but found a directory
    - EMFILE - too many files were open for your operating system to handle
    - ENOENT - an action expected a file, but did not find one
    - ENOTDIR - an action expected a directory, but found something else
    - ENOTEMPTY - an action expected an empty directory, but found one with data in it
    - EPERM - an attempt to do something that you currently don’t have permissions to do
  - EPIPE - an attempt to write data to a connection that had been closed
