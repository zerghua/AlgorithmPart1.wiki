#Quicksort 
###Basic plan 
* Shuffle the array
* Partition so that, for some j:
* * - entry a[j] is in place
* * - no larger entry to the left of j 
* * - no smaller entry to the right of j 
* Sort each piece recursively.

```
private static int partition(Comparable[] a, int lo, int hi){
    int i = low, j = hi+1;
    while(true){
        while(less(a[++i], a[lo])) if(i==hi) break;
        
        while(less(a[lo], a[--j])) if(j==lo) break;
        
        if(i>=j) break;
        exch(a,i,j);
    }
    exch(a,lo,j);
    return j;
}


public class Quick {
    private static int partition(Comparable[] a, int lo, int hi){...}

    public static void sort(Comparable[] a){
        StdRandom.shuffle(a);
        sort(a,0,a.length-1);
    }
    
    private static void sort(Comparable[] a, int lo, int hi){
        if(hi<=lo) return;
        int j= partition(a,lo,hi);
        sort(a,lo,j-1);
        sort(a,j+1,hi);
    }
}
```

###Quicksort: implementation details
Partitioning in-place. Using an extra array makes partitioning easier(and stable), but is not worth the cost.   

Preserving randomness. Shuffling is needed for performance guarantee.   


###Quicksort properties 
Proposition. Quicksort is an in-place sorting algorithm.  



##Selection 
Goal. Given an array of N items, find the kth smallest item.  
Ex. Min(k=0), max(k=N-1), median(k=N/2).  

##Application.
* Order statistics.
* Find the "top k"

###Use theory as a guide. 
* Easy NlogN upper bound.  How?
* Easy N upper bound for k = 1,2,3. How?
* Easy N lower bound. Why?



##Quick-select
```
public static Comparable select(Comparable[] a, int k){
    StdRandom.shuffle(a);
    int lo = 0, hi = a.length-1;
    while(hi>lo){
        int j = partition(a,lo,hi);
        if(j<k) lo = j+1;
        else if(j>k) hi = j-1;
        else return a[k];
    }
    return a[k];
}
```

Proposition. Quick-select takes linear time on average.   


##Duplicate keys.
###Often, purpose of sort is to bring items with equal keys together.    
* Sort population by age. 
* Find collinear points. 
* Remove duplicates from mailing list. 
* Sort job applicants by college attended. 

Typical characteristics of such applications.   
* Huge array. 
* Small number of key values.


###Dijkstra 3-way partitioning
* Let v be partitioning item a[lo].
* Scan i from left to right. 
* * - (a[i] < v): exchange a[lt] with a[i]; increment both lt and i
* * - (a[i] > v): exchange a[gt] with a[i]; decrement gt
* * - (a[i]== v): increment i

```
private static void sort(Comparable[] a, int lo, int hi){
    if(hi<=lo) return;
    int lt = lo, gt = hi;
    Comparable v = a[lo];
    int i=lo;
    while(i<=gt){
        int cmp = a[i].compareTo(v);
        if(cmp < 0) exch(a, lt++, i++);
        else if(cmp >0) exch(a, i, gt--);
        else i++;
    }
    sort(a,lo, lt-1);
    sort(a,gt+1, hi);
}
```

Bottom line. Randomized quicksort with 3-way partitioning reduces running time from linearithmic to linear in broad class of applications.  


##Sorting applications. 
* Find the median. 'Binary search in a database.
* Identify statistical outliers.
* Find duplicates in a mailing list. 

* Data compression.
* Computer graphics. 
* Computational biology.
* Load balancing on a parallel computer.


##Which sort to use?
* Applications have diverse attributes. 
* Stable?
* Parallel?
* Deterministic?
* Keys all distinct?
* Mutiple key types?
* Linked list or arrays?
* Large or small items?
* Is your array randomly ordered?
* Need guaranteed performance?
