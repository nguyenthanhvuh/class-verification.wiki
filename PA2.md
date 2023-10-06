# CS695/SWE699 (Fall'03)

# PA2: Scalability and Abstraction

## Goal

In this assignment, you have 2 parts.  Part 2.1 you will show that symbolic execution approach you did in PA1 *does not* scale, i.e., it does not work when you have a large DNNs.  Part 2.2 you will implement and show that thhe **interval** abstraction approach you studied in class scale much better.

Just like with PA1, you will use Python (3.x is preferred) and the Z3 SMT solver for part 2.1 of this assignment. **Do not** use external libraries or any extra tools (other than `z3-solver`). If you are stuck, you can post your question as a discussion on Piazza.

## Part 1: Scalability Issue of Symbolic Execution

Here you will show that symbolic execution does not scale on large neurons. 
1. You will create a function `create_random` that takes as input a list of positive integers representing the sizes of the neurons `[#inputs, #ofnumbers, #ofneurons, ..., #outputs]`, and create a neural network of that size with *random* weights and bias (e.g., between say -5 and 5).
1. You will run symbolic execution on this network as you did in PA1, get its results, and time the solving process.  
1. You will do this for various sizes of neurons until you feel that your computer cannot handle it anymore. 
    - Note: you will reuse these networks to measure and compare execution time using abstraction in Part 2.
1. Finally, you will plot the results: the `x-axis` will show the size of the neurons (for simplicity, the product of all numbers in the input list) and the `y-axis` shows the time.  

Feel free to be creative in this process (e.g., play around with different sizes/layers), and discuss your findings in the `README` file. Below gives some code example

```python
# Create a random network from a given number of inputs, hidden neurons, and outputs
l = [2,3,4,3,3]   # 2 inputs, 3 hidden layers (with 3,4,3 hidden neurons for respective hidden layer 1, 2, 3), and 3 outputs.
dnn = create_random_nn(l)

symbolic_state = my_symbolic_execution(dnn)

# time the execution
import time
st = time.time()
_ = z3.solve(symbolic_state)
print('time to solve: ', time.time() - st)
```


## Part 2:  Abstract Interval Domain

We will reuse the following DNN with 2 inputs, 2 hidden layers, and 2 outputs.
![](./files/dnn1.png)


1. **DNN Encoding**: We can encode this DNN and additional details using Python. Note this is exactly as PA1.

    ```python
    # (weights, bias, use activation function relu or not)
    n00 = ([1.0, -1.0], 0.0, True)
    n01 = ([1.0, 1.0], 0.0, True)
    hidden_layer0 = [n00,n01]

    n10 = ([0.5, -0.2], 0.0, True)
    n11 = ([-0.5, 0.1], 0.0, True)
    hidden_layer1 = [n10, n11]

    # don't use relu for outputs
    o0 = ([1.0, -1.0], 0.0, False)  
    o1 = ([-1.0, 1.0], 0.0, False)
    output_layer = [o0, o1]

    dnn = [hidden_layer0, hidden_layer1, output_layer]
    ```

In this DNN, the outputs of the neurons in the hidden layers (prefixed with `n`) are applied with the `relu` activation function, but the outputs of the DNN (prefixed with `o`) are not.  These settings are controlled by the `True`, `False` parameters as shown above.  Also, this example does not use `bias`, i.e., bias values are all 0.0's as shown. Note that all of these settings are parameterized and I deliberately use this example to show these how these parameters are used (e.g., `relu` only applies to hidden neurons, but not outputs).

1. **Interval (Abstract) Value**: Now you will implement a function called `my_interval_execution` that takes as inputs the dnn and a precondition over inputs, represented by the list of intervals over inputs. The function then evaluate our `dnn` over these input intervals, and obtain a list of output intervals, representing values of the outputs. More specifically, `my_interval_execution` returns a dictionary that contains input, output, and hidden nodes as keys and intervals as values (e.g., 'i0': [-2,1]'o0':[0, 7] 'n0_0':[-3,4], etc).  With `my_interval_execution`, youcan do various tasks, including: 

    1. Simulating a concrete execution

    ```python
    # example1: simulating a concrete execution
    # finding outputs when inputs are fixed [i0 == 1, i1 == -1]
    states = my_interval_execution(dnn, pre={'i0':[1,1], 'i1':[-1,-1]})

    print(states)
    # {'n0_0': [2.0, 2.0], 'n0_1': [0.0, 0.0], 'n1_0': [2.0, 2.0], 'n1_1': [0.0, 0.0], 'n2_0': [1.0, 1.0], 'n2_1': [-1.0, -1.0], 'n3_0': [1.0, 1.0], 'n3_1': [0.0, 0.0], 'o0': [1.0, 1.0], 'o1': [-1.0, -1.0]}

    # example2
    states = my_interval_execution(dnn, pre)

    ```
With these states capturing neurons mapping to interval values, you can do various tasks, including: 


    ```python
        # finding outputs when inputs are fixed [i0 == 1, i1 == -1]
        states = my_interval_execution(dnn, pre={'i0':[1,1], 'i1':[-1,-1]})
        print(states.outputs)
    ```
1. Checking assertions, i.e., verifying/proving properties about the DNN or disproving/finding counterexamples

    ```python
        print("Prove that if (n0_0 > 0.0 and n0_1 <= 0.0) then o0 > o1")
        g = z3.Implies(z3.And([n0_0 > 0.0, n0_1 <= 0.0]), o0 > o1)
        print(g)  # Implies(And(i0 - i1 > 0, i0 + i1 <= 0), o0 > o1)
        z3.prove(z3.Implies(symbolic_states, g))  # proved

        print("Prove that when (i0 - i1 > 0 and i0 + i1 <= 0), then o0 > o1")
        g = z3.Implies(z3.And([i0 - i1 > 0.0, i0 + i1 <= 0.0]), o0 > o1)
        print(g)  # Implies(And(i0 - i1 > 0, i0 + i1 <= 0), o0 > o1)
        z3.prove(z3.Implies(symbolic_states, g))
        # proved

        print("Disprove that when i0 - i1 >0, then o0 > o1")
        g = z3.Implies(i0 - i1 > 0.0, o0 > o1)
        print(g)  # Implies(And(i0 - i1 > 0, i0 + i1 <= 0), o0 > o1)
        z3.prove(z3.Implies(symbolic_states, g))
        # counterexample
        # [n0_1 = 15/2,
        # i1 = 7/2,
        # o0 = -1/2,
        # o1 = 1/2,
        # n1_0 = 0,
        # i0 = 4,
        # n1_1 = 1/2,
        # n0_0 = 1/2]
    ```

## TIPS 

1. It is strongly recommend that you do interval abstraction on this DNN example **by hand** first before attempt any coding.  This example is small enough that you can work out step by step.  For example, you can do these two steps
   1. First, obtain the intervals of each neurons and outputs by hand (e.g., on a paper) for the given DNN
   2. Then, put what you have in code but also for the given DNN. Use simplie list for intervals if you'd like (e.g.,  `i0 = [0, 3], i1 = [None, -1]` represent `0 <= i0 <= 3` and `i1 < -1`), then compute intervals for hidden neurons and outputs, etc)
   3. Finally, convert what you have into a general program that would work for any DNN inputs.

1. Using `Tensorflow Keras` (or `Pytorch`)
   In my example above, I create a DNN using simple Python lists.  But you can also use `Tensorflow Keras` (or `Pytorch`) to create a DNN.  It might be simpler that way as then you can reuse existing methods from these Python packages.  You will still need to implement symbolic execution, just that instead the input DNN being Pythong lists, they are now Tensorflow or Pytorch.  Also note that if you use `tensorflow` or `pytorch`, then be sure to indicate what packages are needed to run your program in the **README** file, i.e., `pip install ...`.

   Below is the tensorflow representation of the DNN example above. 

   ```python
    import tensorflow as tf
    from tensorflow import keras
    from tensorflow.keras.models import Sequential
    from tensorflow.keras.layers import Dense
    from tensorflow.keras import activations

    model = Sequential()

    # layer 0: nodes n00, n01
    model.add(Dense(units=2,
                    input_shape=(2, ),    # 2 inputs (i.e., i0, i1 in the Figure)
                    activation=activations.relu,  # relu activation
                    kernel_initializer=tf.constant_initializer(
                        [[1.0, 1.0],  # weights of n00
                        [-1.0, 1.0]  # weights of n01
                        ]),
                    bias_initializer=tf.constant_initializer(
                        [[0.0],  # bias of n00
                        [0.0]]  # bias of n01
                    ), 
                    dtype='float64'
                    ))

    # layer 1: nodes n10, n11
    model.add(Dense(units=2,
                    activation=activations.relu,
                    kernel_initializer=tf.constant_initializer(
                        [[0.5, -0.5], [-0.2, 0.1]]),
                    bias_initializer=tf.constant_initializer([[0.0], [0.0]]),
                    dtype='float64'
                    ))

    # last layer: nodes represent outputs o0, o1
    model.add(Dense(units=2,
                    activation=None,  # no activation function for output nodes
                    kernel_initializer=tf.constant_initializer(
                        [[1.0, -1.0], [-1.0, 1.0]]), # weights of o0, o1
                    bias_initializer=tf.constant_initializer([[0.0], [0.0]]),  # bias of o0, o1
                    dtype='float64'
                    ))
       ```
    

## Conventions and Requirements

Your program must have the following  (all of these are given in the concrete example [above](#complete-example))

1. Part 1
1. a main function `my_interval_execution(dnn)` that 
    - takes as input the DNN, whose specifications are given as example above (or using `tensorflow` or `pytorch`)
    - This goes without saying: do not hard-code the DNN in your program (e.g., do not hardcode the example given above in your code).  Your program should work with any DNN input.
    - returns *symbolic states* of the DNN represented as a `Z3 expression` (a formula) as shown above
    - this goes without saying but do NOT write this function only to work with the given example (i.e., do not hard-code the weight values etc in your program). This function should work with any DNN input (though it could be slow for big DNN's).
1. in your resulting formula, you must name 
    - the `nth` input  as `in` (e.g., the first input is `i0`)
    - the `nth` output as `on` (e.g., the second output is `o1`)
    - the `jth` neuron at the `ith` layer as `ni_j`.  Note that the first layer is the `0th` layer
1. a testing function `test()` where you copy and paste pretty much the complete examples given above to demonstrate that your SE works for the given example. In summary, your `test` will include
    - the specification of the 2x2x2x2 DNN in the Figure
    - run the symbolic execution on the dnn  (as shown above, it should output the dimension of the dnn and runtime)
    - output the symbolic states results
    - apply Z3 to the symbolic states to obtain
    - random inputs and associated outputs
    - simulate concrete execution
    - checking the 3 assertions as shown
1. another testing function `test2()` where you create another DNN:
    - The DNN will have 
        - the same number of 2 inputs and 2 outputs, but 3 hidden layers where each layer  has 4  neurons, i.e., a 2x4x4x4x2 DNN.
        - non-0.0 bias values.
    - then on this DNN, do every single tasks you did in `test()`  (run SE on it, output results, apply Z3 etc).  You will need to have 2 assertions that are true and 1 assertion that is false (just like above).
    - Initially you might randomly generate weights and bias values, but it is likely that you will need to manually adjust them so that you can prove some correct assertions (randomly generated values probably will not give you a meaningful DNN with any asserted properties).


You can be as creative as you want, but your SE must not run for too long and must not take up too much space (e.g., do not generate over 50MB of files).  Use the `README` to tell me exactly how to compile/run your program, e.g., `python3 se.py`.


## What to Turn In

You must turn in a **zip file** containing the following files. Use the following names:

1. the zip file must be named `pa4-yourlast-firstname.zip`
1. One single main source file `se.py`. Indicate in the README file on how I can run it.
   1. your file should include at least a `my_symbolic_execution` function and two test functions `test1 and test2()` as indicated above
1. a `readme.txt` file (**IMPORTANT**: see the details below, I've made some additional requirement)
1. 2 screen shots showing how (1) you start your program (e.g., the commands used to compile and run your program) and (2) the end of the run 
1. Nothing else, do not include any binary files or anything else.

The `readme.txt` file should be a _plain ASCII text file_ (not a Word file, not an RTF file, not an HTML file) consisting of the following:

1. **Comlete run** show how you run your program **AND** the its complete outputs, e.g.,

   ```sh
   $ python3 se.py   #this should execute both test1() and test2 
   ....              #and show me all outputs (something similar to the outputs for the complete example above)
   ```

1. **Answer the following questions about your SE**

   1. Briefly describe your SE algorithm (if you use the one from the book or anywhere, briefly summarize)
   2. What modifications (if any) did you made to make your SE work?
   3. What do you think the most difficult part of this assignment?  (e.g., programming symblic execution, using Z3, etc)
   4. What advice do you give other students (e.g., students in this class next year) about this PA?

## Grading Rubric

### Grading (out of 20 points):

- 15 points — for a complete SE as described
  - 10 points if your SE works for the given example (i.e., `test()` produces similar results)
  - 3 points if your SE works for the addition example you created
  - 2 points if your SE works on my own example (not provided). This means you should try to generalize your work and test it on various scenarios.
- 5 points — for the answers in the README
  - 5 — clear explanations on running the program and thorough answers for the given questions
  - 2 — vague or hard to understand; omits important details
  - 0 — little to no effort, or submitted an RTF/DOC/PDF file instead of plain TXT

