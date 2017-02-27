#generics

##Parameterized stack
Guiding principles: welcome compile-time error; avoid runtime error.  

```
// change String to Item
public class Stack<Item>{
    private Node first = null;

    private class Node{
        Item item,;
        Node next;
    }
   
    
    void push(Item item){
        Node oldFirst = first;
        first = new Node();
        first.item = item;
        first.next = oldFirst;
    }
    
    Item pop(){
        Item item = first.item;
        first = first.next;
        return item;
    }
    
    boolean isEmpty(){
        return first == null;
    }
}
```
```
// Java does not allow generic array init, so had to use cast.
public class FixedCapacityStack<Item>{
    private Item[] s;
    private int N = 0;
    
    public FixedCapacityStackOfStrings(int capacity){//cheat
        s = (Item[])new Object[capacity];
    }
    
    public boolean isEmpty(){return N==0;}
    
    public void push(Item item){s[N++] == item;}
    
    public String pop(){return s[--N];} // loitering
    
    // better code for pop(), no loitering.
    public Item pop(){
        Item item = s[--N];
        s[N] = null; 
        return item;
    }
}
```

##Wrapper type.
Each primitive type has a wrapper object type.  
Ex.: Integer is wrapper type for int.  

Autoboxing: Automatic cast between a primitive type and its wrapper.  


###Syntactic sugar. Behind the scenes casting.  
```
    Stack<Integer> s = new Stack<Integer>();
    s.push(17);        // s.push(new Integer(17));
    int a = s.pop();   // int a = s.pop().intValue();
```



##Iteration 

Design challenge. Support iteration over stack items by client, without revealing the internal representation of the stack.   

Java solution. Make stack implement the Iterable interface.  


###What is Iterable?
Has a method that returns an Iterator.   

```
Iterable interface
public interface Iterable<Item>{
    Iterator<Item> iterator();
}
```

###What is Iterator?
Has a method hasNext() and next().  

```
Iterator interface
public interface Iterator<Item>{
    boolean hasNext();
    Item next();
    void remove(); // optional, use at your own risk
}
```

###Why make data strcutures Iterable?
Java supports elegant client code.    

"foreach" statement(shorthand)  
```
for(String s : stack) StdOut.println(s);
```

equivalent code(longhand)  
```
Iterator<String> i = stack.iterator();
while(i.hasNext()){
    String s = i.next();
    StdOut.println(s);
}
```


##Stack Iterator: linked-list implementation  
```
import java.util.Iterator;

public class Stack<Item> implements Iterable<Item>
{
    ...
    public Iterator<Item> iterator(){return new ListIterator();}
    
    private class ListIterator implements Iterator<Item>{
        private Node current = first;
        public boolean hasNext(){return current != null;}
        public void remove(){ /*not supported */}
        public Item Next(){
            Item item = current.item;
            current = current.next;
            return item;
        }
    }
}
```

##Stack Iterator: array implementation 
```
import java.util.Iterator;

public class Stack<Item> implements Iterable<Item>
{
    ...
    public Iterator<Item> iterator(){return new ReverseArrayIterator();}
    
    private class ReverseArrayIterator implements Iterator<Item>{
        private int i= N;
        public boolean hasNext(){return i>0;}
        public void remove(){ /*not supported */}
        public Item Next(){ return s[--i];}
    }
}
```


##Bag API
Main application. Adding items to a collection and iterating(when order doesn't matter)  

```
public class Bag<Item> implements Iterable<Item>{
    Bag()
    void add(Item x)
    int size()
    Iterable<Item> iterator()
}
```


###Java collections library 
Implementation.   
* java.util.ArrayList uses resizing array.  
* java.util.LinkedList uses linked list.  



##Stack applications
* Parsing in a compiler.
* Java virtual machine.
* Undo in a word processor.
* Back button in a web browser.
* PostScript language for printers.
* Implementing function calls in a compiler. 
* ...


##Function calls
###How a compiler implements a function.
Function call: push local environment and return address.  
Return: pop return address and local environment.  

Recursive function. Function that calls itself.   
Note. Can always use an explicit stack remove recursion.  


##Dijkstra's two-stack algorithm 
* Value: push onto the value stack. 
* Operator: push onto the operator stack.
* Left parenthesis: ignore.
* Right parenthesis: pop operator and two values; push the result of applying that operator to those values onto the operand stack.


##Arithmic expression evaluation 
```
public class Evaluate{
    public static void main(String[] args){
        Stack<String> ops = new Stack<String>();
        Stack<Double> vals = new Stack<Double>();
        while(!StdIn.isEmpty()){
            String s = StdIn.readString();
            if     (s.equals("(")) ; // continue
            else if(s.equals("+")) ops.push(s);
            else if(s.equals("*")) ops.push(s);
            else if(s.equals(")")){
                String op = ops.pop();
                if(op.equals("+")) vals.push(vals.pop() + vals.pop());
                if(op.equals("*")) vals.push(vals.pop() * vals.pop());
            }
            else vals.push(Double.parseDouble(s));
        }
        StdOut.println(vals.pop());
    }
}
```