# Analysis of Algorithms
## Scientific method:  
*  **Observe**, some feature of the natural world.   
*  **Hypothesize**, a model that is consistent with observations.  
*  **Predict**, events using the hypothesis.  
*  **Verify**, the predictions by making further observations.   
*  **Validate**, by repeating until the hypothesis and observations agree.  


3Sum problem:
BF: 3 for loops  o(n^3)

tilde notation: ignore lower order terms.
```  
1+2+...+N                ~ 1/2 * n^2  
1+ 1/2 + 1/3 + ... 1/N   ~ lnN  
3-sum triple loop        ~ 1/6 * n^3  
```  


##Order of growth classification  
* constant  
* logarithmic  
* linear  
* linearithmic  
* quadritic  
* cubic  
* exponetial  


##Memory
```
Type     Bytes
boolean  1
byte     1
char     2
int      4
float    4
long     8
double   8
char[]   2N+24
int[]    4N+24
double[] 8N+24

Typical memory usage for objects in Java
Object overhead: 16 bytes
Reference:        8 bytes
Padding:          8 bytes/object
String of length N    ~ 2N bytes of memory
```