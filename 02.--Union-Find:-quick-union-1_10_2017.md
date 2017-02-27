##Quick Union(lazy approach)
Data structure: interger array id[] of size N  
Interpretation: id[i] is parent of i, root of i is id[id[id[...]]]. tree.  

```
0 1 2 3 4 5 6 7 8 9  
0 1 9 4 9 6 6 7 8 9   
```
 
Find: check if p and q have the same root.  
Union: To merge components containing p and q, set the id of p's root to id of q's root. (change only one value in array, the second's root becomes root of first one's root)

```
public class QuickFindUF{
	private int[] id; 
	
	public QuickFindUF(int N){
		id = new int[N];
		for(int i=0;i<N;i++) id[i] = i;
	}
	
    public int root(int i){
        while(i != id[i]) i = id[i];
        return i;
    }
    
	public boolean isConnected(int p, int q){
		return root(p) == root(q);
	}
	
	public void union(int p, int q){
        id[root(p)] = root(q);
	}
}
```

###Quick union defect:
Tree can get tall and find becomes too expensive(o(n)).


##Improvement 1: weighting
###Weighted quick-union. 
* Modify quick-union to avoid tall trees.   
* keep track of size of each tree(number of objects).  
* Balance by linking root of the smaller tree to root of larger tree.   


Data structure: the same as quick-union, but maintain extra array sz[i] to count number of objects in tree rooted at i. 

```
Find:  logN 
    return root(p) == root(q);
Union: logN
    int i = root(p);
    int j = root(q);
    if(i == j) return ;
    if(sz[i] < sz[j]){id[i] = j; sz[j] += sz[i];}
    else {id[j] = i; sz[i] += sz[j];}
```

Proposition: depth of any node x is at most lgN.   
Size of tree containing x can double at most lgN times, because it doubles only when sz[i] >= sz[j]   


##Improvement 2: path compression(flatten out tree).   
Quick union with path compression, just after computing the root of p, set the id of each examined node to point to that root.  


* Two path implementation: add second loop to root() to set the id[] of each examined node to the root. 
* Simpler one-pass variant: Make every other node in path point to its grandparent(thereby having path length)  
```
private int root(int i){
    while(i != id[i]){
        id[i] = id[id[i]]; // only one extra line of code
        i = id[i];
    }
}
```

##Union-find application.
Percolation: a model for many physical systems   
* N-by-N grid of sites.
* Each site is open with probability p(or blocked with probability 1-p)
* System percolates iff top and botton are connected by open sites. 


###Monte Carlo simulation(to find the p)
* Initialize N-by-N whole grid to be blocked.  
* Declare random sites open until top connected to bottom.   
* Vacancy percentage estimates p*.  