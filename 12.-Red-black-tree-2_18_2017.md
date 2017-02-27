#2-3 search trees 
Allow 1 or 2 keys per node.   
2-node: one key. two children.  
3-node: two keys, three children.  

Perfect balance. Every path from root to null link has same length.  
Symmetric order. Inorder traversal yields keys in ascending order.  



#Red-Balck BSTs
##left-leaning red-black BSTs 
- 1. Represent 2-3 tree as a BST. 
- 2. use "internal" left-leaning links as "glue" for 3-nodes.


##An equivalent definition 
A BST such that:  
- No node has two red links connected to it. 
- Every path from root to null links has the same number of black links. 
- Red links lean left.


###Left-leaning red-black BSTs: 1-1 correspondence with 2-3 trees. 


###Observation.  Search is the same as for elementary BST(ignore color)


###Remark. Most other ops(e.g ceiling, selection) are also identical.


Each node is pointed to by precisely one link(from its parent) -> can encode color of links in nodes.   
```
private static final boolean RED = true;
private static final boolean BLACK = false;

private class Node{
    Key key, 
    Value val, 
    Node left, right;
    boolean color; // color of parent link
}

private boolean isRed(Node x){
    if (x == null) return false; // null links are black
    return x.color == RED;
}
```

###Left rotation. Orient a (temporarily) right-leaning red link to lean left. 
```
private Node rotateLeft(Node h){
    assert isRed(h.right);  // require to be true
    Node x = h.right;
    h.right = x.left;
    x.left = h;
    x.color = h.color;
    h.color = RED;
    return x;
}
```

###Right rotation. Orient a left-leaning red link to (temporarily) lean right.
```
private Node rotateLeft(Node h){
    assert isRed(h.left);  // require to be true
    Node x = h.left;
    h.left = x.right;
    x.right = h;
    x.color = h.color;
    h.color = RED;
    return x;
}
```

###Color flip. Recolor to split a (temporary) 4-node.
```
private void flipColors(Node h){
    assert isRed(h);
    assert isRed(h.left);
    assert isRed(h.right);
    h.color = RED;
    h.left.color = BLACK;
    h.right.color = BLACK;
}
```

###Basic strategy. Maintain 1-1 correspondence with 2-3 trees by applying elementary red-black BST operations. 


Same code handles all cases.   
- Right child red, left child black: rotate left. 
- Left child, left-left grandchild red: rotate right.
- Both children red: flip colors. 

```
private Node put(Node h, Key key, Value val){
    if(h == null) return new Node(key, val, Red); //insert at bootom and color red.
    
    if cmp = key.compareTo(h.key);
    if(cmp < 0) h.left =put(h.left, key, val);
    else if (cmp > 0) h.right = put(h.right, key, val);
    else h.val = val; 
    
    if(isRed(h.right) && isRed(h.left)) h = rotateLeft(h);
    if(isRed(h.left) && isRed(h.left.left)) h = rotateRight(h);
    if(isRed(h.left) && isRed(h.right)) flipColors(h);
    
    return h;
}
```

Proposition. Height of tree is <= 2lgN in the worst case.   

Property. Height of tree is ~ 1.00lgN in typical application.  


#B-Trees
File system model   

Page. Contiguous block of data(4k chunk)  
Probe. First access to a page(from disk to memory)  

Property. Time required for a probe is much larger than time access data within a page.   

Cost model. Number of probes.   

Goal. Access data using minimum number of probes.   

B-tree. Generalize 2-3 trees by allowing up to M-1 key-link pairs per node.   
- At least 2 key-links pairs at root.
- At least M/2 key-links pairs in other nodes. 
- External nodes contain client keys.
- Internal nodes contain copies of keys to guide search.

