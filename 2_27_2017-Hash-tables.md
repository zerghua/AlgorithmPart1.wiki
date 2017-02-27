#Hash tables
##basic plan
Save items in a key-indexed table(index is a function of the key).   

Hash function. Method for computing array index from key.    


##Issues.
- Computing the hash function. 
- Equality test: Method for checking whether two keys are equal.
- Collision resolution: Algorithm and data structure to handle two keys that hash to the same array index.


##Classic space-time trade-off.
- No space limitation: trivial hash with key as index.
- No time limitation: trivial collision resolution with sequential search. 
- Space and time limitation: hashing(the real world).



##Computing the hash function
Idealistic goal. Scramble the keys uniformly to produce a table index.   
- Efficiently computable.
- Each table index equally likely for each key.


##Java's hash code conventions

All Java classes inherit a method hashCode(), which returns a 32-bit int.   

Requirement. If x.equals(y), then (x.hashCode() == y.hashCode()).  

Highly desirable. if !x.equals(y), then (x.hashCode() != y.hashCode()).   



##Default implementation. Memory address of x.
Legal(but poor) implementation. Always return 17.  


##Java library implementation of String 
```
public final class String{
    private final char[] s;
    private int hash = 0;
    ...
    
    public int hashCode(){
        int h = hash;
        if(h!=0) return h;  // to avoid repeat computing
        for(int i=0; i<length(); i++){
            h = s[i] + (31 * hash);
        }
        hash = h;
        return hash;
    }
}
```


##Hash code design.
"Standard" recipe for user-defined types.   
- Combine each significant field using the 31x + y rule. 
- if field is a primitive type, use wrapper type hashCode().
- if field is null, return 0.
- if field is a reference type, use hashCode(). // applies rule recursively 
- if field is an array, apply to each entry. // or use Arrays.deepHashCode()


##Modular hashing
Hash code. An int between -2^31 and 2^31 - 1. 
Hash function. An int between 0 and M-1(for use as array index.)
```
private int hash(Key key){
    return (key.hashCode() & 0x7fffffff) % M;
}
```


##Collisions.
Collisions. Two distinct keys hashing to same index.   
- Birthday problem -> can't avoid collisions unless you have a ridiculous (quadradic) amount of memory. 
- Coupon collector + load balancing -> collisions will be evenly distributed. 

Challenge. Deal with collisions efficiently.   


##Separate chaining symbol table.
- Hash: map key to integer between 0 and M-1. 
- Insert: put at front of ith chain(if not already there).
- Search: need to search only ith chain. 

```
public class SeparateChainingHashST<Key, Value>{
    private int M = 97;
    private Node[] st = new Node[M];
    
    private static class Node{
        private Object key;
        private Object val;
        private Node next;
        ...
    }
    
    public Value get(Key key){
        int i = hash(key);
        for(Node x = st[i]; x != null; x = x.next){
            if(key.equals(x.key)) return (Value) x.val;
        }
        return null;
    }
    
    public void put(Key key, Value val){
        int i = hash(key);
        for(Node x = st[i]; x != null; x = x.next){
            if(key.equals(x.key)){
                x.val = val;
                return;
            }
        }
        st[i] = new Node(key, val, st[i]);
    }
}
```

##Analysis of separate chaining
Consequence. Number of probes for search/insert is proportional to N/M.   
- M too large -> too many empty chains. 
- M too small -> chains too long. 
- Typical choice: M ~ N/5 ->  constant-time ops.



##Collision resolution: open addressing 
Hash. Map key to integer i between 0 and M-1.   
Insert. Put at table index i if free; if not try i+1, i+2, etc.  

```
public class LinearProbingHashST<Key, Value>{
    private int M = 30001;
    private Value[] vals = (Value[]) new Object[M];
    private Key[]   keys = (Keys[])  new Object[M];
    
    // maybe infinite loop
    public void put(Key key, Value val){
        int i;
        for(i = hash(key); key[i] != null; i = (i+1)% M){
            if(keys[i].equals(key)) break;
        }
        keys[i] = key;
        vals[i] = val;
    }
    
    public Value get(Key key){
        for(int i=hash(key); keys[i] != null; i = (i+1)%M){
            if(key.equals(keys[i])) return vals[i];
        }
        return null;
    }
}
```


###Separate chaining.
- Easier to implement delete. 
- Performance degrades gracefully.
- Clustering less sensitive to poorly-designed hash function.


###Linear probing. 
- Less wasted space.
- Better cache performance. 


How to delete?  
How to resize?  


##Improved versions.
- Two-probe hashing.
- Double hashing. 
- Cuckoo hashing.



##Hash table vs balanced search tree. 
###Hash tables.  
- Simpler to code. 
- No effective alternate for unordered keys. 
- Faster for simple keys(a few arithmetic ops vs logN compares).
- Better system support in Java for Strings(e.g., cached hash code).

###Balanced search trees. 
- Stronger performance guarantee. 
- Support for ordered ST operations. 
- Easier to implement compareTo() correctly than equals() and hashCode().




##Symbol table application.
###Set
- spell checker        dictionary words
- browser              visited pages
- parental control     bad sites
- chess                positions
- spam filter          spam addresses
- credit card          stolen cards


###Dictionary clients



###Indexing clients
File indexing.   
Goal. Given a list of files specified, create an index so that you can efficiently find all files containing a given query string.   


###Concordance
Goal. Preprocess a text corpus to support concordance queries: given a word, finda all occurrences with their immediate contexts.  
map<words, it's index in array>  
print out the previous 4 and following 4 words at that index.  


###Sparse Vectors 
symbol table to represent non-zeros entry.   


