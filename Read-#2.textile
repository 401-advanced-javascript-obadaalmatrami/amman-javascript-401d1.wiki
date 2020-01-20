READ # - Classes, Inheritance, Functional Programming 👍 

Functional Programming :
Functional programming means programming with a distinction between pure code and impure code. Pure code has no side effects. It’s referentially transparent. It means the same results every time you run it. Impure code contains (and often relies on) side effects, so running it twice is different from running it once.

The distinction between pure code and impure code uniquely identifies functional programming and distinguishes it from other paradigms such as procedural and Object Oriented. Procedural is about modeling your solution as sequential steps. Object Oriented is about modeling your solution as communicating objects. Functional programming is about modeling your solution as pure functions.

Pure functions return a value solely based on what was passed into it. The idea behind it is that it will be a pure function if it always returns the same result if the same values are passed into it, and it doesn’t modify values outside of ts scope, that makes it independent from any state in the system. Therefore, a pure function can never mutate data, produce no side effects and can be easily reused. An example of a non pure function will be a function that makes an API call or returns an unpredictable result.

Higher order functions: In Javascript, functions are treated as objects, therefore we can pass functions around as we would any other value. A higher order function is simply a function that operates on other functions. They can take in a function as input, or return one as output

The main tenets of functional programming

Pure Functions
Higher Order Functions
Examples: map, filter, reduce
Immutable State

 # Pure Code
     No Side Effects
     Same Results no matter the number it is run
     Return Value solely by what was passed into it, but 
      does not modify the results
 # Impure Code
     Relies on side effects
     Different output every execution
Objects and Inheritance : 
JavaScript objects use prototype-based inheritance. Its design is logically similar (but different in implementation) from class inheritance in strictly Object Oriented Programming languages like Java and C#.

 # Prototype-Based Inheritance
 # When methods or properties are attached to object's 
    prototype they become available for use on that object 
    and descendants.

Errors :
Error messages are super important tools for debugging broken code. Javascript has many built in error messages, but you can also define your own errors in your programs. It is important to not forget that errors will happen in production. Error logs are kept in order to fix bugs in productions. Writing good error messages is critical for finding and fixing bugs in deployed applications.

Good Error Messages
 # Good Error messages generally contain the below so 
    issues can be fixed based on severity
    1. Timestamp
    2. Message of problem
    3. Cause of Problem
    4. Format
    5. Severity


 # Handing thrown errors is a good way to catch issues and 
  ensure that the functions are used correctly
 # Using try {} catch (error) {}

Error Cheat Sheet 👍 

Type	         Reason
Error   	 generic error
ReferenceError	 an attempt was made to access a variable that is not defined
SyntaxError	 the javascript is not valid
TypeError	  a provided argument was no the allowable type
SystemError	  a Node.js error that occurs when a system error has occurred.


System Error Cheat Sheet : 

EACCESS - an attempt to access a file without the right permissions
EADDRINUSE - an attempt to start a server on a PORT that is already in use
ECONNREFUSED - a connection was deliberately refused by the target machine
ECONNRESET - a connection was forcibly closed by a peer
EEXIST - a file exists and the attempted action required that it didn’t
EISDIR - an action expected to act on a file but found a directory
EMFILE - too many files were open for your operating system to handle
ENOENT - an action expected a file, but did not find one
ENOTDIR - an action expected a directory, but found something else
ENOTEMPTY - an action expected an empty directory, but found one with data in it
EPERM - an attempt to do something that you currently don’t have permissions to do
EPIPE - an attempt to write data to a connection that had been closed


