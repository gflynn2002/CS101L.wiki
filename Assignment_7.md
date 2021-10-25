In this lab we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.

Source Code Screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_7/Screenshots/code-snapshot.png) 

First setup input to ask for file, then open that in 'w' mode. Then create open = 0, set to 0 for every loop(it is used on year, and the mpgs) ask for all sections of the spreadsheet. Then use f.write with {} formatting so you can use all variables at once. Then close it.

Output Screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_7/Screenshots/Output.PNG)

Once the inputs are filled by the user it prints into the file like so, with tabs indicating each column(The last two rows are output done by my testing the second being the successful try.)