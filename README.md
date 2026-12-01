# Remove Duplicates

In this project you will create a program that will remove duplicate values from an ArrayList. 

- [ ] In the main method, create an ArrayList of Integers. 
- [ ] Fill the ArrayList with 20 random Integers in the range 1 to 10 using a for loop. 
- [ ] Print your ArrayList with all values on one line with a space between them using a for loop.
- [ ] Write a static method called removeDuplicates that will receive your ArrayList as a parameter and return the ArrayList with all duplicate values removed. 
  - [ ] The method should also print out the values that it is removing as they are being removed. *You are to do this with nested for loops (use i and j as your loop variables)*. Remember to think about what happens with your index values when you remove an element. 
- [ ] Back in main, print out the ArrayList returned by the method.

Example:
```
Original list:  3 5 1 2 3 9 10 10 7 1 3 4 8 10 7 5 2 6 4 2
Removed:  3
Removed:  3
Removed:  5
Removed:  1
Removed:  2
Removed:  2
Removed:  10
Removed:  10
Removed:  7
Removed:  4
List without Duplicates:  3 5 1 2 9 10 7 4 8 6
```