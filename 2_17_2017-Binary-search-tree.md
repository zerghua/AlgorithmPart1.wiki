##Binary search tree
Definition. A BST is a binary tree in symmetric order.   


###Symmetric order. Each node has a key, and every node's key is:
- Larger than all keys in its left subtree. 
- Smaller than all keys in its right subtree.

```
public Value get(Key key){
    Node x = root;
    while(x != null){
        int cmp = key.compareTo(x.key);
        if(cmp < 0) x = x.left;
        else if(cmp > 0) x = x.right;
        else return x.val;
    }
    return null;
}

public void put(Key key, Value val){
    root = put(root, key, value);
}

private Node put(Node x, Key key, Value val){
    if(x == null) return new Node(key, val);
    int cmp = key.compareTo(x.key);
    if(cmp < 0) x.left = put(x.left, key, val);
    else if (cmp > 0) x.right = put(x.right, key, val);
    else x.val = val;
    return x;
}
```

Remark. Correspondence quick sort to BST if array has no duplicate.   



###Ordered Operations in BSTs
min and max.   

- Floor . Largest key <= to a given key 
- Ceiling. Smallest key >= to a given key 

```
public Key floor(Key key){
    Node x = floor(root, key);
    if(x == null) return null;
    return x.key; 
}

private Node floor(Node x, Key key){
    if(x == null) return null;
    int cmp = key.compareTo(x.key);
    if(cmp == 0) return x; 
    if(cmp < 0) return floor(x.left, key);
    Node t = floor(x.right, key);
    if( t != null) return t;
    else return x;
}
```


###Subtree counts 
In each node, we store the number of nodes in the subtree rooted at that node; to implement size(), return the count at the root.   

Remark. This facilitates efficient implementation of rank() and select().  


###BST implementation: subtree counts 

```
public int size(){
    return size(root);
}

private int size(Node x){
    if(x == null) return 0;
    return x.count;
}

private Node put(Node x, Key key, Value val){
    if(x == null) return new Node(key, val, 1);
    int cmp = key.compareTo(x.key);
    if(cmp < 0) x.left = put(x.left, key, val);
    else if(cmp > 0) x.right = put(x.right, key, val);
    else x.val = val; 
    x.count = 1 + size(x.left) + size(x.right);
    return x;
}
```

###Rank
Rank. How many keys < k?  

```
public int rank(Key key){
    return rank(key, root);
}

private int rank(Key key, Node x){
    if(x == null) return 0;
    int cmp = key.compareTo(x.key);
    if(cmp < 0) return rank(key, x.left);
    else if(cmp > 0) return 1 + size(x.left) + rank(key, x.right);
    else return size(x.left);
}
```

###Inorder traversal
```
public Iterable<Key> keys(){
    Queue<Key> q = new Queue<>();
    inorder(root, q);
    return q;
}

private void inorder(Node x, Queue<Key> q){
    if(x==null) return;
    inorder(x.left, q);
    q.enqueue(x.key);
    inorder(x.right,q);
}
```

###BST Deletion: lazy approach
To remove a node with a given key:  
- set its value to null 
- Leave key in tree to guide searches (but don't consider it equal in search)

Unsatisfactory solution. Tombstone(memory) overload.    


###Deleting the minimum
```
public void deleteMin(){
    root = deleteMIn(root);
}

private Node deleteMin(Node x){
    if(x.left == null) return x.right;
    x.left = deleteMin(x.left);
    x.count = 1 + size(x.left) + size(x.right);
    return x;
}
```

###Hibbard deletion 
To delete a node with key k, search for node t containing key k.   

- Case 0. [0 children] Delete t by setting parent link to null.

- Case 1. [1 child] Delete t by replacing parent link.

- Case 2. [2 children]
- - Find successor x of t. 
- - Delete the minimum in t's right subtree. 
- - Put x in t's spot.

```
public void delete(Key key){
    root = delete(root, key);
}

private Node delete(Node x, Key key){
    if(x == null) return null;
    int cmp = key.compareTo(x.key);
    if(cmp < 0) x.left = delete(x.left, key);
    else if(cmp > 0) x.right = delete(x.right, key);
    else {
        if(x.right == null) return x.left;
        if(x.left ==null) return x.right;
        
        Node t = x;
        x = min(t.right);
        x.right = deleteMin(t.right);
        x.left = t.left;
    }
    x.count = size(x.left) + size(x.right) + 1;
    return x;
}
```
delete is perf is sqrt(N) which is worse than logN   