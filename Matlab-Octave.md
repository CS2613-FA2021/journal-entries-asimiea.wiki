Welcome to my MATLAB journal<br />
<br />

## Syntax and Semantics
|Arithmetic Operators| Symbol |
| -------- | ---- |
| Addition | + |
| Subtraction | - |
| Multiplication | * |
| Division | / |
|Exponent | exp |
| Absolute Value | abs |

|Relational Operators| Symbol |
| -------- | ---- |
| equal| ==|
|Not equal| ~=|
|Greater than| >|
|Lesser than| <|
|Lesser than or equal to| <=|
|Greater than or equal to| >=|

|Logical Operators| Symbol |
| -------- | ---- |
|Logical AND| &|
|Logical OR| | |
|Logical AND with short circuiting| &&|
|Logical OR with short circuiting| | |
|Logical NOT| ~ |

__Conditional Statements__<br /> 
Conditional statements enable you to select at run time which block of code to execute. The simplest conditional statement is an if statement. For example:

````MATLAB
% Generate a random number
a = randi(100, 1);

% If it is even, divide by 2
if rem(a, 2) == 0
    disp('a is even')
    b = a/2;
end
````
if statements can include alternate choices, using the optional keywords elseif or else. For example:

````MATLAB
num = 20;
if(num > 20)
     disp("The number is smaller than 20");
elseif(num < 20)
     disp("The number is lesser than 20");
else
  disp("The number is equal to 20");
end
````
while loop to repeat when condition is true
````MATLAB
i  = 0;
  while(i<20) 
     disp(i);
     i++;
  end
````
for loop to repeat specified number of times.
````MATLAB
for i=1:20
      disp(i);
   end
````
__Function__ <br />
function [y1,...,yN] = myfun(x1,...,xM) declares a function named myfun that accepts inputs x1,...,xM and returns outputs y1,...,yN. This declaration statement must be the first executable line of the function. Valid function names begin with an alphabetic character, and can contain letters, numbers, or underscores.
Files can include multiple local functions or nested functions. For readability, use the end keyword to indicate the end of each function in a file. The end keyword is required when:

Any function in the file contains a nested function.

The function is a local function within a function file, and any local function in the file uses the end keyword.

The function is a local function within a script file.
````MATLAB
function ave = average(x)
    ave = sum(x(:))/numel(x); 
end
````
## Data Structures

 __Cell Array__<br />
A cell array is a data type with indexed data containers called cells, where each cell can contain any type of data. For instance,
````MATLAB
c = {42, rand(5), "abcd"}
````
To access the contents of a cell, enclose indices in curly braces, such as c{1} to return 42 and c{3} to return "abcd". For more information, see Access Data in Cell Array.
Cell arrays are useful for nontabular data that you want to access by numeric index. If you have tabular data, such as data from a spreadsheet, use table or timetable instead. If your data is text only, use string.<br />
__Structures__<br />
A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. Access data in a structure using dot notation of the form structName.fieldName. When you have data that you want to organize by name, you can use structures to store it. Structures store data in containers called fields, which you can then access by the names you specify. Use dot notation to create, assign, and access data in structure fields. If the value stored in a field is an array, then you can use array indexing to access elements of the array. When you store multiple structures as a structure array, you can use array indexing and dot notation to access individual structures and their fields.<br />

__Vector__<br />
A vector is a one-dimensional array of numbers. MATLAB allows creating two types of vectors<br />
Row vectors
Column vectors<br />
<br />Row vectors are created by enclosing the set of elements in square brackets, using space or comma to delimit the elements.
````MATLAB
a = [s o b o]
````
Column vectors are created by enclosing the set of elements in square brackets, using semicolon to delimit the elements.
````MATLAB
a = [s; o; b; o;]
````
Using Vectorization
MATLAB® is optimized for operations involving matrices and vectors. The process of revising loop-based, scalar-oriented code to use MATLAB matrix and vector operations is called vectorization. Vectorizing your code is worthwhile for several reasons:

Appearance: Vectorized mathematical code appears more like the mathematical expressions found in textbooks, making the code easier to understand.

Less Error Prone: Without loops, vectorized code is often shorter. Fewer lines of code mean fewer opportunities to introduce programming errors.

Performance: Vectorized code often runs much faster than the corresponding code containing loops.

__Matrices__<br />
The MATLAB environment uses the term matrix to indicate a variable containing real or complex numbers arranged in a two-dimensional grid. An array is, more generally, a vector, matrix, or higher dimensional grid of numbers. All arrays in MATLAB are rectangular, in the sense that the component vectors along any dimension are all the same length. The mathematical operations defined on matrices are the subject of linear algebra.<br />
MATLAB has many functions that create different kinds of matrices. For example, you can create a symmetric matrix with entries based on Pascal's triangle:
````MATLAB
a = pascal(3)
````
a =<br />
       1     1     1<br />
       1     2     3<br />
       1     3     6<br />
## Supported Paradigms

Functional programming
It is a programming paradigm where programs are written by applying and composing functions. Functions mimic data types which means that they can be bound to names, passed as arguments for other functions, returned from another function.

Object Oriented Programming
 MATLAB supports object oriented programming because it has classes where functions and variables can be defined. MATLAB supports inheritance as well which means that child classes can inherit functions from parent classes.

Procedural Programming 
It is a programming paradigm where a program follows a sequence of instructions that are to be executed in a specific order. The sequence of instructions are called procedures and these procedures can be called at any time during the execution of the program.

## Under the hood
Matlab was originally designed to provide an easy-to-use interface to standard Linear Algebra libraries such as LINPACK/EISPACK and today it's LAPACK. For many other numerical routines they usually provide the references which specific algorithm was implemented.

__Allocating memory__<br />
for Arrays, When you assign a numeric or character array to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. MATLAB also stores information about the array data, such as its class and dimensions, in a small, separate block of memory called a header. For most arrays, the memory required to store the header is insignificant. However, there could be some advantage to storing large data sets in a small number of large arrays as opposed to a large number of small arrays. This is because fewer arrays require fewer array headers.<br />

for Functions, MATLAB handles arguments passed in function calls in the same way that it handles arrays being copied. When you pass a variable to a function, you actually pass a reference to the data that the variable represents. As long as the data is not modified by the called function, the variable in the calling function or script and the variable in the called function point to the same location in memory. If the called function modifies the value of the input data, then MATLAB makes a copy of the original variable in a new location in memory, updates that copy with the modified value, and points the input argument in the called function to this new location.

For example, consider the function myfun, which modifies the value of the array passed to it. MATLAB makes a copy of A in a new location in memory, sets the variable X as a reference to this copy, and then sets one row of X to zero. The array referenced by A remains unchanged.
````MATLAB
A = magic(5);
myfun(A)

function myfun(X)
X(4,:) = 0;
disp(X)
end
````
When you work with large data sets, repeatedly resizing arrays might cause your program to run out of memory. If you expand an array beyond the available contiguous memory of its original location, MATLAB must make a copy of the array and move the copy into a memory block with sufficient space. During this process, there are two copies of the original array in memory. This temporarily doubles the amount of memory required for the array and increases the risk of your program running out of memory. You can improve the memory usage and code execution time by preallocating the maximum amount of space required for the array. 

__References__<br />
www.mathworks.com
www.wikipedia.com
www.tutorialspoint.com
