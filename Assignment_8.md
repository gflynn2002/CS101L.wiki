We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a students grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments.The mean is the average.  To calculate the mean you would sum all the values and divide by the number of values.  If the values we want a mean for are 5, 8, 4, 9 then the mean is𝑚𝑒𝑎𝑛=(5+8+4+ 9) / 4In this case our mean is 6.5The standard deviation is calculated by taking each value and subtracting the mean, and squaring the value.  Divide the sum of those values by the numbers of values, and take the square root of that result.  Using the example above

Source code snapshot:
![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_8/Screenshots/code-snapshot.png)

First import math and statistcs, then setup all lists flags and variables, set a loop to work while run = True, that keeps everything going. Print the menu. For 1 append tests and mtests with the imput,
do the same for 4 but with assignments. For 2 remove a specific number from tests and mtests, same for 5 but with assignments. For 3 clear tests and mtests as well as reseting variables, for 6 do the same but for assignments.
For D print out the table displaying tests with the amount, min, max, average, and standard deviation, do the same for assignments, and the weighted score below it.

Output screenshot:
![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_8/Screenshots/Output.PNG)

The user can answer prompts on the menu to edit lists and display the statistics as well as quiting.