It's a good idea to diagram out the flow of the interview process before you begin.

In the diagram above, the questions q2, q3, q4, and q5 will be the outer loop, and q7 and q7 will be an inner loop.

In order for LogicPull to keep track correctly of all variables inside the loop, you must name the outer loop and inner loop differently.

Before entering a loop, you must initialize a loop counter variable. In q1, we assign a variable `outer_loop` to 0. 

When referencing variables inside a looped question (a name has been given), you must use the loop counter variable (outer_loop) that was set. For example, let's say we are in question q2 and need to assign some logic based.

The outer loop needs to track how many times the inner loop ran. We use a inner_loop_tracker variable to store this data.

Assign a variable for the inner loop counter, and a counter variable to keep track of the total number of times the inner loop has run. An inner loop stores all answers in a single array so you will need to store the total loop run count to figure out which inner loop corresponds to the parent loop.

The reason the condition uses the outer loop counter is becasue this question could appear multiple times and you need to make sure you are referencing the correct loop iteration 