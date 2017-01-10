1. Union Find: given a graph with N objects which some connections between them, return if two objects are connected.

applications of union find:
1. pixels in digital photo,
2. computer in network
3. friends in social network

assume "is connected to" means:
1. reflexive
2. symmetric
3. transitive

connected components, indicates objects in them are connected.
{0} {1 4 5} {2 3 6 7}

Two functions:
1. Find query, check if two objects are in the same components.
2. Union command, replace components containing two objects with their union. 

say if union (2,5), 
{0} {1 4 5} {2 3 6 7} becomes {0} {1 2 3 4 5 6 7}

API:
UF(int N)
void union(int p, int q)
boolean isConnected(int p, int q)
int find(int p)
int count()


test client: read input from file like:
4
4 3
1 2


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



