Welcome to my JavaScript journal<br />
<br />
I believe writing this journal would be an easier experience for me because I have already had experience with the python journal. But the two languages aren't so similar so I'm excited to see where this goes.

## Syntax and Semantics
First things first, Initialializing a class.<br />
````JavaScript
class className{}
````
This is surprisingly more similar to python than java. But here the use of semicolons is back. <br /> In JavaScript constructs such as while, for, if statements, switch, try...catch blocks are identical to how they are in java language.
In JavaScript, to declare a variable you there are certain keywords to use. const, var, let:<br /> 
#### Keyword let 
This keyword lets you declare a variable but this variable cannot be redeclared except in the block of a function.
````JavaScript
let x = 50

let x = 2
//Here you would get a syntax error
````
But,
````JavaScript
let x = 50

redeclaringX{
    let x = 20
    //in the method "redeclaringX" x = 20
}
//x can not be used here outside the function
````
#### Keyword var
This keyword enables you to redeclare any variable as much as you want in a program;<br />
````JavaScript
    var x = 50
    //x = 50

    var x = 20
    //now x = 20

    redeclaringX(){
        //x can be used here
    }
    
    anotherFunction(){
        var x = 66
        //in this function x = 66 but outside x is also 66
    }
````
Also, 
````JavaScript
redeclaringX(){
    var x =50
    //x was declared in the function
}
//x can also be used here
````
#### Keyword const
This keyword can be a bit misleading, it does not declare a constant variable but declares a constant reference to a variable. Meaning you can change the value of the object and you can also change the properties of the object.
````JavaScript
const x = 556
//this is correct


const x;
x=556;
//this is incorrect and would give an error

redeclaringX{
    const x = 44;
    //in this function x = 44
}
//but here x = 556;
````
This keyword is mostly used to declare arrays and 
## Data Structures
Objects of classes should be created outside a class but in the program.
````JavaScript
class className{
    constructor(){}
}
let name = className();
````
JavaScript variables are dynamic meaning one variable can hold values of different types when reassigned.
#### String
String is a variable type that consists of characters written between quotes either single or double.
````JavaScript
example = "This is a string";
anotherExample = 'This is also a string';
````
#### Number
Number is the only type for digits in JavaScript. They can be written with or without decimals
````JavaScript
example = 12;
anotherExample = 1.99;
```` 
#### Boolean
Like java and python boolean variables consist of either true or false.
````JavaScript
example = true;
anotherExample = false;
````
JavaScript consists of numerous libraries, there are at least 24 JS frameworks and around 83 libraries.
## Supported Paradigms
JavaScript is a lightweight, object-oriented, interpreted language best known as the scripting language for web pages but has usefulness is many non-browser environments. JavaScript is mainly known and used for web development.
#### Prototypical inheritance
Prototypical inheritance refers to the ability to access object properties from another object. We use a JavaScript prototype to add new properties and methods to an existing object constructor. We can then essentially tell our JS code to inherit properties from a prototype. Prototypical inheritance allows us to reuse the properties or methods from one JavaScript object to another through a reference pointer function.

All JavaScript objects inherit properties and methods from a prototype:

Date objects inherit from Date.prototype.
Array objects inherit from Array.prototype.
Player objects inherit from Player.prototype.
The Object.prototype is on top of the prototype inheritance chain. ​ Date objects, Array objects, and Player objects all inherit from Object.prototype.


#### Object oriented programming
Object-oriented programming AKA Imperative programming by the name implies it's a pattern of programming using objects, it consists of classes objects and prototypes.
#### Functional programming
Functional programming AKA Declarative programming is a programming pattern centered around functions is involves closures and lambdas to execute some certain task. A closure is a function which has another function embedded inside a function with reference to its lexical scope.
````JavaScript
function closure() {
  const name = "Sobo";
  return function greeting() {
    return "Hello " + name;
  };
} // returns Hello Sobo
````
#### Procedural programming
Procedural Programming uses a structured approach to code the program. The program is broken down to sequences of instructions to be executed by the computer in order.
## Under-the-hood
To run programs 
````JavaScript
node fileName.js
````
Although JavaScript is a scripting language, it may also be used for programming. It's programmed, which implies it's compiled rather than interpreted. The major negative is the slowness, which isn't noticed unless the project is quite huge.
