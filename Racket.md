Welcome to my Racket journal<br />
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

__Conditional Statements__<br /> 
if has one condi­tional expres­sion followed by two result expres­sions the first is eval­u­ated if the condi­tion is true, other­wise the second is eval­u­ated. If you need multiple expres­sions in a branch, you can put them inside an empty let.
````Racket
(if (= a 0)
    0
    (if (< a 0)
        -1
        1))
````
If you only need one branch, use when.  +  Like if, when starts with a condi­tional expres­sion. Unlike if, the body of when can contain any number of expres­sions. If the condi­tion is true, the last body expres­sion is returned as the result. If the condi­tion is false, the whole when expres­sion returns <#void>, a special constant used to signal the absence of a result.
````Racket
(when (= a 0)
    "f"
    0
    'true-result)
````
Cond allows for an unlimited number of condition branches, as well as an optional else branch. cond evaluates the condition on the left side of each branch, stopping at the first one that evaluates as true (or, more accurately, the first one that isn't #false). The right side of the branch is then evaluated. When, for example, the right side can include unlimited number of expressions, but only the final one is returned as a result. #void> is returned if no branches match.
````Racket
(cond
 [(= 42 (* 6 7))
    "foo"
    42
    'first-true-result]
 [(= 42 (+ 21 21)) 'second-true-result]
 [else 'else-result])
````
__Function__ <br />
Option­ally, a func­tion can take argu­ments as input, and return values as output. When a function is defined with define, an iden­ti­fier is used to name it. Using lambda, which can be spelled, a func­tion can also be created without a name (that is, as an anony­mous func­tion). Anywhere a function name is allowed, a lambda expression can appear.
````Racket
(define (plus x y) (+ x y))
(plus 30 12) ; returns 42
((lambda (x y) (+ x y)) 30 12) ; also returns 42
````
## Data Structures

 __Pair__<br />
	A pair is a data structure in which two values are stored. It's impossible to modify a pair once it's been made (meaning, it is immutable). A pair is made with cons. A pair is produced in the same way as a list, but with a dot in the middle of the two values. And the values can be retrieved with car for the first and cdr for the second. If you’ve got exactly two values, great. If you’ve got more, look else­where.
````Racket
(cons 20 21)
(cons "sobo" "asimiea")
````
__List__<br />
	A list can include any number of items. Lists, like the char­ac­ter­istic data struc­tures used in iteration and recur­sion, are optimised for sequential access since they're made up of a series of linked pairs. With short lists, random access (with list-ref) is possible. Random access can be slow for long lists, therefore a vector is the better solution.
````Racket
() ; empty list
(1 2 3) ; three numbers
("a" "b" "c" "d") ; four strings
(1 2 3 ("a" "b" "c" (4 5 6))) ; list with sublists
````
__Vector__<br />
	A vector is an array of values that has been indexed by location and optimised for random access. The length of a vector is always fixed, regardless of whether it is immutable or mutable. With vector, you may create a basic modifiable vector. Vector-ref is used to retrieve values, and vector-set is used to change them. Very similar concept to dictionary in python.
````Racket
(define s (vector 'sobo "asimiea" 18))
s ; '#(sobo "asimiea" 18)
(vector-ref s 0) ; 'sobo
(vector-ref s 1) ; "asimiea"
(vector-ref s 2) ; 18
(vector-set! s 0 'change)
(vector-set! s 1 "also")
s ; '#(change "also" 18)
````
__Association list__<br />
It’s not a distinct data struc­ture, but rather a list where every element is a pair that holds a key and value. Asso­ci­a­tion lists are easy to make and break, with the help of map:
````Racket
(define assns (list (cons 'k1 "v1") (cons 'k2 "v2")))
assns ; '((k1 . "v1") (k2 . "v2"))

(define assns (map cons (range 5) '(a b c d e)))
assns ; '((0 . a) (1 . b) (2 . c) (3 . d) (4 . e))
(define keys (map car assns))
keys ; '(0 1 2 3 4)
(define vals (map cdr assns))
vals ; '(a b c d e)
````
As lists, asso­ci­a­tion lists work with the usual list func­tions. They can also be used with assoc (and its vari­ants assv, assq, and assf) to find partic­ular element pairs.
````Racket
(define assns (map cons (range 5) '(a b c d e)))
(assoc 3 assns) ; '(3 . d)
````
__Hash Table__<br />	
A hash table is a mapping of keys to values, which can them­selves be any data type. Hash values can be retrieved with hash-ref. A hash table can be mutable—meaning, values can be added, deleted, or updated—or immutable. An immutable hash table is created with hash . A mutable hash table is created with make-hash, and then can be changed with hash-set. A hash table compares keys by default using equal? There are other hash tables that use the speedier equality func­tions (eq? and eqv?) You can use hasheq or make-hasheq if your keys are only symbols. A vector is faster than a hash table, thus it's the best option if you can utilize sequential integers for keys.
````Racket
(define ht (hash
            'foo "bar"
            '(1 2 3) expt
            42 #'(start-zombie-apocalypse)))

(hash-ref ht '(1 2 3)) ; #<procedure:expt>
(hash-ref ht 42) ; #<syntax:5:17 (start-zombie-apocalypse)>
(hash-ref ht 'foo) ; "bar"

; the two different ways of creating hash tables top for immutable and bottom for mutable

(define s (make-hash))
(hash-set! s 'foo "bar")
(hash-ref s 'foo) ; "bar"
(hash-set! s 'foo 42)
(hash-ref s 'foo) ; 42
````
__Structure type__<br />
A structure type is a user-defined data structure that has an unusual amount of fields. A structure type, like a hash table, permits access to its fields by name. The struc­ture-type defi­n­i­tion, like a vector, determines the number of fields. The struct form defines the structure type itself, as well as a predicate and getters (and setters, for mutable struc­ture types) for each field.
````Racket
(struct style (color size weight) #:transparent #:mutable)
(define s (style "red" 42 'bold))
s ; (style "red" 42 'bold)
(style? s) ; #t
(style-color s) ; "red"
(set-style-color! s "blue")
(style-color s) ; "blue"
````
## Supported Paradigms

Functional programming
Racket is part of a group of languages known as functional programming languages, which also includes Scheme, Common Lisp, and Haskell. Functional programming is a programming approach in which functions take specific data as input, process it, and return a result. In functional programming, programmers avoid muta­tion and reliance on state, both of which are typical in other languages.
Each function's behaviour is contained in the absence of state and mutation. As a result, it's easier to prove things about that behaviour, whether through study (if you're a computer scientist) or testing (if you're a programmer).
However, there are situations when the functional-programming technique isn't appropriate, particularly when dealing with functions that are employed for their side effects, such as println. In Racket, the rule of thumb is to use functional programming where possible and to deviate from it when necessary.

Functional Reactive Programming
Functional reactive programming (FRP) is a programming paradigm that uses the building blocks of functional programming to create reactive programming. FRP can been used to develop GUIs, robots, games with the goal of explicitly modelling time to simplify these challenges.

Object Oriented Programming
 Racket supports object oriented programming because it has classes where functions and variables can be defined. Racket supports inheritance as well which means that child classes can inherit functions from parent classes.

Language Oriented Programming
Aka LOP, is the concept of solving a programming problem by inventing a new programming language and then developing a program using it. Invented languages are often called DSLs, Domain Specific Language.


## Under the hood
__#LANG__
This specifies what language a racket source code should be interpreted in. It is always the first line of the code and there can be only one in each file.<br />

Racket is a scripting language which means that it is interpreted at the runtime. An added advantage of interpreted languages is that they are easy to test and debug. The biggest disadvantage of scripting languages is that they are slower than other languages like C++, java etc. Racket is used as a scripting language by many video game companies during game development.<br />

Racket uses malloc and allocation functions that are provided by a garbage collector. Racket CGC uses a conservative garbage Collector that recognizes pointers at the beginning of allocated objects. Racket 3m uses a precise garbage collector that moves objects during collection.<br />

__DrRacket__ (previously DrScheme) is praised for its simplicity and appeal to newbie programmers in introductory computer science courses that teach Scheme or Racket. The IDE was created for use with the TeachScheme! project (now ProgramByDesign), a Northeastern University and a number of linked universities outreach effort aimed at recruiting high school students to college-level computer science courses. The editor has syntax and run-time error highlighting, parenthesis matching, a debugger, and an algebraic stepper. Support for several "language levels" is one of its student-friendly characteristics (Beginning Student, Intermediate Student and so on).

__References__<br />
www.beautifulracket.com
www.wikipedia.com
