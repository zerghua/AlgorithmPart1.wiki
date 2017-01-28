#Fundamental data types
* Value: collection of objects.  
* Operations: insert, remove, iterate, test if empty  
* intent is clear when we insert  

##Stack API
```
public class StackOfStrings{
    private Node first = null;

    private class Node{
        String item,;
        Node next;
    }
    
    StackOfStrings()
    
    void push(String item){
        Node oldFirst = first;
        first = new Node();
        first.item = item;
        first.next = oldFirst;
    }
    
    String pop(){
        String item = first.item;
        first = first.next;
        return item;
    }
    
    boolean isEmpty(){
        return first == null;
    }
    
}
```

##Stack: linked-list implementation performance

* Runtime: Every operation takes constant time in the worst case.  
* Memory: A stack with N items uses ~40N bytes.  


## Stack: array implementation 
use array s[] to store N items on stack.  
* push(): add new item at s[N]  
* pop(): remove item from s[N-1]  

Defect, stack overflows when N exceeds capacity.[stay tuned]

```
public class FixedCapacityStackOfStrings{
    private String[] s;
    private int N = 0;
    
    public FixedCapacityStackOfStrings(int capacity){//cheat
        s = new String[capacity];
    }
    
    public boolean isEmpty(){return N==0;}
    
    public void push(String item){s[N++] == item;}
    
    public String pop(){return s[--N];} // loitering
    
    // better code for pop(), no loitering.
    public String pop(){
        String item = s[--N];
        s[N] = null; 
        return item;
    }
}
```

##Array implementation consideration

###Overflow and underflow. 
* Underflow: throw exception if pop from an empty stack.   
* Overflow: use resizing array for array implementation.  
* Null item: We allow null items to be inserted.
* Loitering: Holding a reference to an object when it is not longer needed. 


##Stack: resizing-array implementation 

###First try.
* push(): increase size of array s[] by 1.  
* pop(): decrease size of array s[] by 1.  

###Too expensive:
* need to copy all items to a new array.   
* Challenge: ensure that array resizing happens infrequently.  
* if array is full, create a new array of twice the size, and copy items.   

```
public ResizingArrayStackOfStrings(){ s= new String[1];}

public void push(String item){
    if(N == s.length) resize(2*s.length);
    s[N++] = item;
}

private void resize(int capacity){
    String[] copy = new String[capacity];
    for(int i=0; i<N; i++) copy[i] = s[i];
    s = copy;
}
```

## How to shrink array?

###First try.
* push(): double size of array s[] when array is full.   
* pop(): halve size of array s[] when array is one-half full.  

###Too expensive in worst case.
* Consider push-pop-push-pop... sequence when array is full.  
* Each operation takes time proportional to N.  


##Efficient solution. 
* push(): double size of array s[] when array is full.  
* pop(): halve size of array s[] when array is one-quarter full.  

```
public String pop(){
    String item = s[--N];
    s[N] = null;
    if(N>0 && N == s.length/4) resize(s.length/2);
    return item;
}
```

### Amortized analysis.
* Average running time per operation over a worst-case sequence of operations.   
* Proposition. Starting from an empty stack, any sequence of M push and pop operation takes time proportional to M.   

###Running time:
```
            best    worst   amortized
construct   1       1       1
push        1       N       1
pop         1       N       1
size        1       1       1
```


###memory usage:
* ~ 8N when full.  
* ~ 32N when one-quarter full.  


##Linked-list implementation.(individual faster)
* Every operation takes constant time in the worst case.   
* Use extra time and space to deal with links.   

##Resizing-array implementation.(amortized faster, individual might slow.)
* Every operation takes constant amortized time.   
* Less wasted space.   


# Queue API
```
public class QueueStrings{
    QueueStrings()
    void enqueue(String items)
    String dequeue()
    boolean isEmpty()
}

public class linkedQueueOfStrings{
    private Node first, last;
    private class Node{
        String item,;
        Node next;
    }
    
    public boolean isEmpty(){return first== null;}
    
    public void enqueue(String item){
        Node oldLast = last;
        last = new new Node();
        last.item = item;
        last.next = null;
        if(isEmpty()) first = last;
        else oldLast.next =last;
    }
    public String dequeue(){
        String item = first.item;
        first = first.next;
        if(isEmpty()) last = null;
        return item;
    }
}
```