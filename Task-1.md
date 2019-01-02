## Environment:
1) Download and setup [IDE](https://www.jetbrains.com/idea/);
2) Create a local folder on your machine and setup this repository;
3) Run IDE and create a JAVA project that will be named as "Study2019";
4) Push the project to this repository in **_master_** branch;
5) Remember: each new task have to be solved in a new branch (**_task1_**, **_task2_**, etc).

## Task description:
Need to implement an algorithm that allows to sort numbers by order.

## Task criteries:
1) User should be able to enter numerics via console;
2) User should be able to choose a sort option either by ascending or by descending;
3) User should be able to watch list of entered numerics and sorted list in console.

### Review 1
Mistakes:
- If I don't see source code I will not able to understand how I should enter values.
- Result has got different form. I imply that the first result is shown vertically and the second one is horizontally. Please, fix it. Implement horizontal output.

Advantages:
- The solution uses Java Collections.

Improvements:
1) Add possibility to choose language: EN, RU
2) Please, implement your own sort algorithm. (read about Bubble sort, pretty simple solution)
3) The programm must have three steps:
    * Select language;
    * Enter values (for instance, enter 23 and push "Enter" button on keyboard, then enter 56 and push "Enter" button, etc);
    * After step 2 the programm should always ask an user either to continue enter values or display result.
4) Sort algorithm have to be implemented in a separate function
5) Add a single function that will display the result. 