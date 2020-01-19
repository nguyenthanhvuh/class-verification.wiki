# Paper Info
  - Paper Name
  - Author
  - Conference or Journal, Year

# Problem
- What problem does the paper attempt to solve?
- Why is it interesting? Why do I care ?  
- How do existing works solve it? Limitation

- Give a concrete code example, e.g.,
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



