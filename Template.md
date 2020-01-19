# Paper Info
  - Paper Name
  - Author
  - Conference or Journal, Year

# Problem
Here, you want to use an example to describe the problem the paper attempts to solve.  Also use the example (if possible) to show why the problem is interesting and why it is difficult for existing works.  For example,

The paper attempts to find inputs reaching difficult program locations. Consider the following code snippet:  

```c
int foo(x, y){
  if (2**x == 64 && y = 123){
     //L
     assert(0);
  } 
}
```

In the above code, the goal is to find whether we can violate the assertion, i.e., we can reach line `L`.  If we can, then that means the program has a bug because it violates an assertion.  

Existing works such as fuzzing are not adequate because it is difficult to fuzz the exact values of x and y that allows the program to go to `L`.  

- What is the proposed approach, how does it solve it?  



