## Syntax and Semantics
#### Introduction
This is my first journal entry. This is the first time I have had to learn a programming language at my own pace without any defined structure. I am really excited for this class but I am also scared/nervous as it is my first experience with this learning experience. I use GitHub to log my projects and I am surprised the journal entries do not count as commits on the graph.<br />
#### Week 1
I started reading the textbook(think python 2). I created my first class and ran my first python program "Hello, World".
```python
class myFirstClass:
        print('Hello, World')
```
Unlike java, in python after each line there is no need to add ';' but lines must be separated either by a new line or if they are on the same line by a ';'. There are certainly similarities like the 'types'. I also noticed python seems more relaxed when it comes to structure for instance it is acceptable to print '40++4' but in java that's an error. Also if you try to concatenate a string and an int you get an error in python. Important to remember the acronym PEMDAS for the order of operations.<br />
P- parentheses<br />
E- exponential<br />
M- multiplication<br />
D- division<br />
A- addition<br />
S- subtraction<br />For commenting use '#'. 
```python
# this is a comment
```
From the book I learned how to define and call functions.
```python
def printName():
        print('My name is Sobo')
```
'def' is a keyword used to define a function. The name of the function is 'printName' and the empty parentheses after the name indicates that this function takes no parameters.<br />
From w2schools.com, I learned how to create a class, an object and how to use the __init__ function and how to initialize methods. The __init__ method is a constructor method that allows a method to initialize attributes of the class.
```python
class school:
        def __init__(self,name,stId):
                self.name = name
                self.stId = stId

        def printName():
                print(name)
        
        def printId():
                print(stId)
```
Inheritance in python  is very similar to inheritance in java.
```python
class class(school):

```
Here the parent class is 'school' and the child class is 'class'. The 'class' method can inherit methods from the school class like 'printName' & 'printId'

#### Week 2


## DATA STRUCTURES AND LIBRARIES
## SUPPORTED PARADIGMS
## UNDER-THE-HOOD
#### TO-DO
 Start the assignment.