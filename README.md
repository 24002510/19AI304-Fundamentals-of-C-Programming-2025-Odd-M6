# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6.
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.

# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union abc {
    int a;
    char b;
};

int main() {
    union abc var;
    union abc *ptr;

    ptr = &var;

    var.a = 90;

    printf("Integer value = %d\n", ptr->a);
    printf("Character value = %c\n", ptr->b);

    return 0;
}
# Output:
<img width="570" height="212" alt="image" src="https://github.com/user-attachments/assets/d64c91ee-6a1f-4c27-b899-8ea3c33f80f6" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


