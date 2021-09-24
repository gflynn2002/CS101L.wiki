The Great and Powerful Flarsheim
You’ll need to use many types of loops for this assignment.  Some may be nested in others, for instance you may have an outer loop in a game that keeps playing, and an inner loop performing another iterative task.  You’ll want to think and experiment with the best ways to implement.  In this lab, the great prognosticator “Flarsheim”, will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  Your program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of just find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound them with the result. They are then asked if they want to play again.  The player may enter Y or N only. You can work on this bottom up or top down.  Bottom up means working on individual low level details first.  For instance, possibly write the code to get input for the remainder of 3.  Remember it has to validate that, so the loop should continue to run while the user gives bad input.  Top down means you work on the overall flow first without any details filled in.  Possibly create the outer loop to continue playing, then with successive iterations keep applying more detail.

Source Code Screenshot

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_3/Screenshots/Lab%20code.PNG)
First print intro, set playagain to y, while playagain is y repeat all of this. Get rem3 as an integer input, and test to make sure it is between 0 and 2. Get rem5 and rem7, and check to make sure they aren't the same. Then test for everything between 1 to 101 if their modulo(%) or remainder is equal to rem3, rem5, and rem7 respectively. Once it finds a number that satisfies all equations print it to tell user their number was found. Then ask if the user wants to play again putting in y or Y repeats code, n or N ends it.

Output Screenshot

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_3/Screenshots/Lab%20Output.PNG)

It asks for your remainder when divided by 3, when divided by 5, and when divided by 7. Then it outputs your number and asks if you want to play again.