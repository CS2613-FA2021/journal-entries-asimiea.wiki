Welcome to my JavaScript journal<br />
<br />

## Syntax and Semantics
## Data Structures
#### Pair:
	A pair holds two values. A pair is made with cons, and the values can be retrieved with car and cdr. 
	If you’ve got exactly two values, great. If you’ve got more, look else­where.<br/>
#### List:
	A list holds any number of values. 
	Because lists are made from a sequence of linked pairs, they’re opti­mized for sequen­tial access, 
	and thus are the char­ac­ter­istic data struc­tures used in iteration and recursion. 
	Random access (with list-ref) is feasible with short lists. For long lists, random access can be slow, so a vector is the better option.
#### Vector:
	A vector is an array of values, indexed by loca­tion and opti­mized for random access. 
	Though vectors come in immutable and mutable vari­ants, the length of a vector is always fixed.
	A basic mutable vector can be made with vector. Values are retrieved with vector-ref, and changed with vector-set!
#### Association list:
	The humble asso­ci­a­tion list is often over­looked for small jobs. 
	It’s not a distinct data struc­ture, but rather a list where every element is a pair that holds a key and value (aka an association)
#### Hash Table:
	A hash table is a mapping of keys to values, which can them­selves be any data type. Hash values can be retrieved with hash-ref
	A hash table can be mutable—meaning, values can be added, deleted, or updated—or immutable. 
	An immutable hash table is created with hash (as demon­strated above). A mutable hash table is created with make-hash, and then can be changed with hash-set!
#### Structure type:
	A structure type is a userdefined data structure with an arbitrary number of fields. 
	Like a hash table, a structure type allows access to its fields by name. Like a vector, the number of fields is fixed by the structuretype definition.
	
## Supported Paradigms
## Under the hood