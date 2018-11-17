# Determinant

This program is a solution for Problem 35 at http://bitsplease.pythonanywhere.com.

It has was originally implemented in C (using static memory allocation) and then C++ (using dynamic memory allocation).

Problem statement: Evaluate determinant of a n * n matrix.

Input format:  
Line 1: size of square matrix.
Line 2: contains the matrix itself.

Output format:  
Determinant of the matrix.

Functions implemented in the program:

1. Enter
2. Minor
3. detA

### **Enter:-**
Use this function to enter the matrix elements and store it in a 2-Dimensional array for which the determinant is to be evaluated.

### **Minor:-**
An intermediate function which returns a Minor of the A(i, j)th element. Is used in the detA function for evaluating minors of the first row of the matrix, since the determinant is being evaluated along the row.
This function can be used to evaluate the minor along any row/column by specifying them in the function's parameters.

### **detA:-**
The determinant function, which returns the determinant of the entered matrix. It uses the Minor matrix returned by the Minor function to evaluate the minor determinant of each element in the 1st row, which is then used to evaluate the determinant of the matrix along the row.
