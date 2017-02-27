##Callbacks
Goal: sort any type of data  
Q: How can sort() know how to compare data of types Double, String and java.io.File without any information about the type of an item's key?  

Callback = reference to executable code.   
Client passes array of objects to sort() function.   
The sort() function calls back object's compareTo() method as needed.   

Implementation callbacks.   
* Java: interfaces.
* C: function pointers. 
* C++: class-type functions.
* C#: delegates. 
* Python, Perl, ML, Javascript: first-class functions.


##Selection sort:
* In iteration i, find index min of smallest remaining entry.
* Swap a[i] and a[min].
even if array is sorted, it still takes o(n^2) compare.  


##Insertion sort(about 2X faster than selection sort)
* In iteration i, swap a[i] with each larger entry to its left.

Running time depends on order.  
Best case: N-1 compares and 0 exchanges. sorted order  
Worst case: reversed sorted order.  


##Partially sorted arrays. 
Def. An inversion is a pair of keys that are out of order.   

Def. An array is partially sorted if the number of inversion is <= cN.   
* Ex 1. A subarray of size 10 appended to a sorted subarray of size N. 
* Ex 2. An array of size N with only 10 entries out of place. 

Proposition. For partially sorted arrays, insertion sort runs in linear time.   
Pf. Number of exchanges equals the number of inversions.   
Number of changes = exchanges + (N-1)  


##Shellsort:
```
public class Shell{
    public static void sort(Comparable[] a){
        int N = a.length;
        int h = 1; 
        while(h< N/3) h = 3*h + 1; // 1, 4, 13, 40 ... 3x+1 increment sequence
        
        while(h>=1){ // h-sort the array
            for(int i=h;i<N;i++){
                for(int j=i; j>=h && less(a[j], a[j-h]); j-=h) exch(a, j, j-h);
            }
            h = h/3;
        }
    }
}
```


##Shuffle sort(shuffle)
* Generate a random real number for each array entry. 
* sort the array. 

Proposition. Shuffle sort produces a uniformly random permutation of the input array, provided no duplicate values.   

Drawback. Need to pay cost of sort?  


##Knuth shuffle(linear runtime)
* In iteration i, pick integer r between 0 and i uniformly at random.
* swap a[i] and a[r].
```
public static void shuffle(Object[] a){
    int N = a.length;
    for(int i=0;i<N;i++){
        int r = StdRandom.uniform(i+1);
        exch(a, i, r);
    }
}
```