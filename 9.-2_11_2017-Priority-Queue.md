#Priority queue 
Collections. Insert and delete items. which item to delete?   

##Priority queue API 
Requirement. Generic items are Comparable.  
```
public class MaxPQ<Key extends Comparable<Key>>
{
    MaxPQ()
    void insert(Key v)
    Key delMax()
    boolean isEmpty()
}
```

##Priority queue applications
* Event-driven simulation.    [customers in a line, colliding particles]
* Numerical computation.      [reducing roundoff error]
* Data compression.           [Huffman codes]
* Graph searching.            [Dijkstra's algorithm, Prim's algorithm]    
* Number theory.              [sum of powers]
* Artificial intelligence.    [A* search]    
* Statistics.                 [maintain largest M values in a sequence]
* Operating system.           [load balancing, interupt handling]
* Discrete optimization.      [bin packing, scheduling]
* Spam filtering.             [Bayesian spam filter]


##Priority queue client example 
* Challenge. Find the largest M items in a stream of N items.
* Fraud dectection: isolate $$ transactions.
* FIle maintenance: find biggest files or directories. 

Constraint. Not enough memory to store N items.  

```
MinPQ<Transaction> pq = new MinPQ<Transaction>();
while(StdIn.hasNextLine()){
    String line = StdIn.readline();
    Transaction item = new Transaction(line);
    pq.insert(item);
    if(pq.size()>M) pq.delMin();
}
```

###Priority queue elementary implementation
```
Implementation      insert      del max     max
-------------------------------------------------
unordered           1           N           N
ordered             N           1           1
goal                logN        logN        logN
```

##Complete binary tree.
binary tree. empty or node with links to left and right binary tree.  
Complete tree. Perfectly balanced, except for bottom level.  

Property. Height of complete tree with N nodes is [lgN].  
Pf. Height only increases when N is a power of 2.  


##Binary heap representations
Binary heap. Array representation of a heap-ordered complete binary tree.   

##Heap-ordered binary tree. 
Keys in nodes.  
Parent's key no smaller than childen's keys.   

##Array representation.
* indices start at 1. 
* Take nodes in level order. 
* No explicit links needed. 



##Binary heap properties
Proposition. Largest key is a[1], which is root of binary tree.   

Proposition. Can use array indices to move through tree.  
* Parent of node at k is k/2 
* Children of node at k are at 2k and 2k+1


##Promotion in a heap   
Scenario. Child's key becomes larger than than it's parent's key.   

###To eliminate the violation:
* exchange key in child with key in parent. 
* Repeat until heap order restored. 

Peter principle. Node promoted to level of incompetence.   

```
private void swaim(int k){
    while(k>1 && less(k/2,k)){
        exch(k,k/2);
        k=k/2;
    }
}
```

##Insertion in a heap
* Insert. Add node at end, then swim it up. 
* Cost. At most 1 + lgN compares. 

```
public void insert(key x){
    pq[++N] = x;
    swim(N);
}
```


##Demotion in a heap. 
Scenario. Parent's key becomes smaller than one(or both) of its children's.   

##To eliminate key violation:
* Exchange key in parent with key in larger child. 
* Repeat until heap order restored. 

```
private void sink(int k){
    while(2*k <= N){
        int j=2*k;
        if(j<N && less(j,j+1))j++; // find larger of 2 childen
        if(!less(k,j))break;
        exch(k,j);
        k=j;
    }
}
```

##Delete the maximum in a heap 
* Delete max. exchange root with node at end, then sink it down. 
* Cost. At most 2LgN compares. 

```
public Key delMax(){
    Key max = pq[1];
    exch(1, N--);
    sink(1);
    pq[N+1] = null;  // prevent loitering
    return max;
}


private boolean less(int i, int j) {
    return pq[i].compareTo(pq[j]) < 0; 
}

private void exch(int i, int j){
    Key t= pq[i]; pq[i] = pq[j]; pq[j] = t;
}
```

##Binary heap considerations
* Immutability of keys.
* Assumptions: client does not change keys while they're on the PQ.
* Best practice: use immutable keys. 

##underflow and overflow. 

* Minimum-oriented prority queue. 
* Replace less() with greater. 
* Implement greater(). 


##Other operations.(can implement with sink() and swim())
* Remove an arbitrary item. 
* Change the priority of an item. 


##Immutability: implementing in Java
* Data type. Set of values and operations on those values. 
* Immutable data type. Can't change the data type value once created. 
```
public final class Vector{
    private final int N;
    private final double[] data; 
    
    public Vector(double[] data){
        this.N = data.length;
        this.data = new double[N];
        for(int i=0; i < N; i++) this.data[i] = data[i];
    }
}
```

Immutable. String, Integer, Double, Color, Vector, Transaction, Point2D   
Mutable. StringBuilder, Stack, Counter, Java array.  


###Advantages.
- simplifies debugging.
- safer in presence of hostile code. 
- simplifies concurrent programming.
- Safe to use as key in priority queue or symbol table. 

Disadvantage. Must create new object for each data type value.   


##Heapsort 
Basic plan for in-place sort  
- create max-heap with N keys. 
- Repeatedly remove the maximum key.


##Heap construction 
```
First pass. Build heap using bottom-up method.  

for(int k=N/2; k>=1; k--){
    sink(a,k,N);
}

Second pass.
- Remove the maximum, one at a time.
- Leave in array, instead of nulling out. 
while(N>1){
    exch(pq, 1, N);
    sink(pq, 1, --N);
}
```

##Heapsort: mathematical analysis 
Proposition. Heap construction uses <= 2N compares and exchanges.   
Proposition. Heapsort uses <= 2NlgN compares and exchanges.  

##Significance. In-place sorting algorithm with NlogN worst-case. 
* Mergesort: no, linear extra space. 
* Quicksort: no, quadratic time in worst case. 
* Heapsort: yes.


##Bottom line. Heapsort is optimal for both time and space, but: 
- Inner loop longer than quicksort's.
- Makes poor used of cache memory.
- Not stable. 


##Event-driven simulation 
Goal. Simulate the motion of N moving particles that behave according to the laws of elastic collision.  


## Hard disc model.
- Moving particles interact via elastic collisions with each other and walls. 
- Each particle is a disc with known position, velocity, mass and radius. 
- No other forces. 


##Significance. Relates macroscopic observables to microscopic dynamics. 
- Maxwell-Boltzmann: distribution of speeds as a function of temperature. 
- Einstein: explain Brownian motion of pollen grains. 















