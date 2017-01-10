## Union Find: 
given a graph with N objects which some connections between them, return if two objects are connected.

### applications of union find:
1. pixels in digital photo,
2. computer in network
3. friends in social network

###assume "is connected to" means:
1. reflexive
2. symmetric
3. transitive

###connected components, indicates objects in them are connected.
{0} {1 4 5} {2 3 6 7}

Two functions:  
1. Find query, check if two objects are in the same components.   
2. Union command, replace components containing two objects with their union.  

say if union (2,5), 
{0} {1 4 5} {2 3 6 7} becomes {0} {1 2 3 4 5 6 7}

```
API:
UF(int N)
void union(int p, int q)
boolean isConnected(int p, int q)
int find(int p)
int count()
```

test client: read input from file like:
4
4 3
1 2

```
public static void main(String[] args){
    int N = StdIn.readInt();
    UF uf = new UF(N);
    while(!StdIn.isEmpty()){
        int p = StdIn.readInt();
        int q = StdIn.readInt();
        if(!uf.connected(p,q)){
            uf.union(p,q);
            StdOut.println(p + " " + q);
        }
    }
}
```

##Quick Find(eager approach) 
Data structure: 
interger array id[] of size N
Interpretation: p and q are connected iff they have the same id.

```
0 1 2 3 4 5 6 7 8 9
0 1 1 8 8 0 0 1 8 8
```

find: check if p and q have the same id.  o(1)

union: to merge components containing p and q, change all entries whose id equals id[p] to id[q], change the first group id to the second one.  o(n)

```
public class QuickFindUF{
	private int[] id; 
	
	public QuickFindUF(int N){
		id = new int[N];
		for(int i=0;i<N;i++) id[i] = i;
	}
	
	public boolean isConnected(int p, int q){
		return id[p] == id[q];
	}
	
	public void union(int p, int q){
		int pid = id[p];
		int qid = id[q];
		for(int i=0;i<id.length;i++ {
			if(id[i] == pid) id[i] = qid;
		}
	}
}
```

to process N objects, it will require o(N^2), too slow.
quadradic algorithm does not scale.
















