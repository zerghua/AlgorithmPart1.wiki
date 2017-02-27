##Merge sort
Basic plan.  
* Divide array into two halves.
* Recursively sort each half. 
* Merge two halves.

```
private static void merge(Comparable[] a, Comparable[] aux, int lo, int mid, int hi){
    assert isSorted(a, low, mid);
    assert isSorted(a, mid+1, hi);
    
    for(int k=lo; k<=hi; k++) aux[k] = a[k];
    
    int i = lo, j = mid+1;
    for(int k=lo; k<= hi; k++){
        if(i > mid)   a[k] = aux[j++];
        else if(j>hi) a[k] = aux[i++];
        else if(less(aux[j], aux[i])) a[k] = aux[j++];
        else          a[k] = aux[i++];
    }
}
```

##Assertions
Assertion.  Statement to test assumption about your program.  
* Help detect logic bug.
* Document code.

Java assert statement. Throws exception unless boolean conditon is ture.  

Can enable or disable at runtime => No cost in production code.  
* java -ea MyProgram  // enable assertion
* java -da MyProgram  // disable assertion(default)


###Best practices. Use assertions to check internal invariants;
assume assertion will be disabled in production code.   


###MergeSort
```
public class Merge{
    private static void merge(...){} // as before
    
    private static void sort(Comparable[] a, Comparable[] aux, int lo, int hi){
        if(hi<=low) return;
        int mid = lo + (hi - lo)/2;
        sort(a, aux, low, mid);
        sort(a, aux, mid+1, hi);
        merge(a, aux, lo, mid, hi);
    }
    
    public static void sort(Comparable[] a){
        aux = new Comparable[a.length];
        sort(a, aux, 0, a.length-1);
    }
}
```

###Running time estimate 
Proposition. Mergesort uses at most NlgN compares and 6NlgN array accesses to sort any array of size N.   

Proposition. If D(N) satisfies D(N) = 2D(N/2) + N for N>1, with D(1) = 0, then D(N) = NlgN.  


##Mergesort: practical improvements
###1. Use insertion sort for small subarrays. 
* Mergesort has too much overhead for tiny subarrays. 
* Cutoff to insertion sort for = 7 items. 
```
private static void sort(Comparable[] a, Comparable[] aux, int lo, int hi){
    if(hi<=low + CUTOFF - 1){
        Insertion.sort(a,lo,hi);
        return;
    }  
    int mid = lo + (hi - lo)/2;
    sort(a, aux, low, mid);
    sort(a, aux, mid+1, hi);
    merge(a, aux, lo, mid, hi);
}
```
###2. stop if already sorted.
* Is biggest item in first half <= smallest item in second half?
* Helps for partially-ordered arrays.
```
private static void sort(Comparable[] a, Comparable[] aux, int lo, int hi){
    if(hi<=low + CUTOFF - 1){
        Insertion.sort(a,lo,hi);
        return;
    }  
    int mid = lo + (hi - lo)/2;
    sort(a, aux, low, mid);
    sort(a, aux, mid+1, hi);
    if(less(a[mid], a[mid+1])) return;
    merge(a, aux, lo, mid, hi);
}
```

###3. Eliminate the copy to auxiliary array. 
Save time(but not space) by switching the role of the input and auxiliary array in each recursive call.   



##Botton-up Mergesort 
Basic plan   
* Pass through array, merging subarrays of size 1.
* Repeat for subarrays of size 2,4,8,16....

Botton line. No recursion needed!  

```
public class MergeBU
{
    private static Comparable[] aux;
    
    private static void merge(Comparable[] a, int lo, int mid, int hi){} // as before

    public static void sort(Comparable[] a){
        int N = a.length;
        aux = new Comparable[N];
        for(int sz=1; sz<N; sz = sz+sz)
            for(int low =0; lo < N-sz; lo+=sz+sz)
                merge(a, lo, lo+sz-1, Math.min(lo+sze+sz-1, N-1));
    }
}
```

##Sorting complexity 
###Computational complexity. Framework to study efficiency of algorithms for solving a particular problem X.   

Model of computation. Allowable operations.   
* Cost model. Operation counts.
* Upper bound. Cost guarantee provided by some algorithm for X. 
* Lower bound. Proven limit on cost guarantee of all algorithms for X. 
* Optimal algorithm. Algorithm with best possible cost guarantee for X. 

```
Example: sorting. 
Model of computation: decision tree. 
Cost model: # compares.
Upper bound: ~ NlgN from mergesort. 
Lower bound: ?
Optimal algorithm:?
```

###Compared-based lower bound for sorting
Proposition. Any compare-based sorting algorithm must use at least lg(N!) ~ NlgN compares in worst-case.   


* Compares? Mergesort is optimal with respect to # compares.
* Space? Mergesort is not optimal with respect to space usage.


* Partially-ordered arrays. Depending on the initial order of the input, we may not need NlgN compares.(insertion sort requires only N-1 compares if input array is sorted)  

* Duplicate keys. Depending on the input distribution of duplicates, we may not need NlgN compares.(stay tuned for 3-way quicksort)  

* Digital properties of keys. We can use digit/character comapres instead of key compares for numbers and strings.(stay tuned for radix sort)  


##Comparator
Comparable interface: sort using a type's natural order.  


##Comparator interface: sort using an alternate order.  

Required property. Must be a total order  

Comparator interface: system sort
To use with java system sort:
* Create Comparator object.
* Pass as second argument to Arrays.sort().

```
String[] a;
Arrays.sort(a);
Arrays.sort(a, String.CASE_INSENSITIVE_ORDER); 
Arrays.sort(a, Collator.getInstance(new Local("es")));
Arrays.sort(a, new BritishPhoneBookOrder());
```

##Comparator interface: implementing
To implement a comparator:   
* Define a nested class that implements the Comparator interface.
* Implement the compare() method. 
```
public class Student{
    public static final Comparator<Student> BY_NAME = new ByName();
    public static final Comparator<Student> BY_SECTION = new BySection();
    
    private final String name;
    private final int section; 
    
    ... 
    private static class ByName implements Comparator<Student>{
        public int compare(Student v, Student w){
            return v.name.compareTo(w.name);
        }
    }

    private static class BySection implements Comparator<Student>{
        public int compare(Student v, Student w){
            return v.section - w.section;
        }
    }
}

Arrays.sort(a, Student.BY_NAME);
Arrays.sort(a, Student.BY_SECTION);
```

##Stability
A typical application. First sort by name; then sort by section.  


A stable sort preserve relative order of items with equal keys.  


* Stable sort: Insertion sort and merge sort.
* Not Stable: selection sort, shellsort. (have long-distance exchange)