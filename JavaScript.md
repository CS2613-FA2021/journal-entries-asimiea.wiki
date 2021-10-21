Welcome to my JavaScript journal<br />
<br />
I believe writing this journal would be an easier experience for me because I have already had experience with the python journal. But the two languages aren't so similar so I'm excited to see where this goes.

## Syntax and Semantics
First things first, Initialializing a class.<br />
````JavaScript
class className{}
````
This is surprisingly similar to python is more similar to python than java. But here the use of semicolons is back. <br /> In JavaScript constructs such as while, for, if statements, switch, try...catch blocks are identical to how they are in java language.
In JavaScript, to declare a variable you there are certain keywords to use. const, var, let:<br /> 
#### Keyword let: 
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
#### Keyword var:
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
#### Keyword const:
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
name = className();
````
## Supported Paradigms
JavaScript is a lightweight, object-oriented, interpreted language best known as the scripting language for web pages but has usefulness is many non-browser environments. 
## Under-the-hood
To run programs 
````JavaScript
node fileName.js
````

