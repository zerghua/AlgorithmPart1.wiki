##Symbol tables 
###Key-value pair abstraction. 
- Insert a value with specified key.
- Given a key, search for the corresponding value.


###Symbol table applications.
- dictionary
- book index
- file share
- financial account 
- web search 
- compliler
- routing table
- DNS
- reverse DNS
- genomics
- file system 

###Conventions
- Values are not null.  
- Method get() returns null if key not present.   
- Method put() overwrites old value with new value.   


###Equality test
All Java classes inherit a method equals(). 


###Compare each significant field:
- if field is a primitive type, use ==
- if field is an object, use equals()
- if field is an array, apply to each entry.  alternatively, use Arrays.equals(a,b) or Arrays.deepEquals(a,b) but not a.equals(b)



###Sequential search in a linked list
Data structure. Maintain an unordered linked list of key-value pairs.   

Search. Scan through all keys until find a match.   
Insert. Scan through all keys until fina a match; if not match add to front.   


Binary search in an ordered array
Data structure. Maintain an ordered array of key-value pairs.

Rank helper function. How many keys<k?