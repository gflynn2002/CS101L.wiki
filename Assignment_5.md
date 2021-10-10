Make a library id system that checks if it is valid and says what school and grade the student is in. The id must be 10 characters long, the first 5 characters must be letters a-z, the 6th character must be 1-3 and the 7th must be 1-4.

Source Code Screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_5/Screenshots/code-snapshot.png)

Import string first. Then define character value it sets a number for each letter in input. Then define check digit it makes sure it is valid. define is_valid it tests to make sure that it passes all of the id requirements. Then define get school, which tells what school the user is in, and get grade which defines what grade level the user is. Then put up title and subtitle centered and a bar of = for design.  Below it print the input prompt which will show up with an input for the card_num variable. If the card_num var is empty it ends the program. It then tests if it is a valid id using the functions and returns True or False. If false it returns an error message. If true it prints that out and the school and grade of user.

Output Screenshot:

![](https://github.com/gflynn2002/CS101L/blob/main/Assignment_5/Screenshots/Output%20Screenshot.PNG)

The user side of things is very simple. The program presents its startup screen, asks the user for their library id, and then runs the tests as explained above.