# Activity: Managing Student Data Using Structures

## Introduction

In this activity, we will explore a C program designed to manage student records using structures. The program demonstrates how to initialize structures with default values, handle user input, and display formatted output. By the end of this activity, we will have a solid understanding of structures, macros, string manipulation, and basic I/O operations in C.

## Learning Outcomes

By the end of this activity, we will be able to:

1.  Learn how to initialize a structure with default values using macros.
2.  Understand how to read and process user input using `scanf()`.
3.  Learn how to handle newline characters when reading strings.
4.  Display formatted output using `printf()`.

## Walkthrough

We will go through defining a Student structure, initializing it, and reading and working with multiple student records. This will involve defining the structure, initializing and printing a single student's details, reading student data from user input, and handling multiple student records.

### Problem Statement:

Write a C program to manage student records where:

1. A structure `Student` holds the student's name, student number, and fees paid.
2. Initialize the student structure with default values using a macro.
3. Allow the user to input the student's name, number, and fees paid.
4. Display the inputted details.

### Requirements:

1. **Structures:** Define and use a structure to hold student details.
2. **Macros:** Use a macro to initialize the structure with default values.
3. **Input Functions:** Use `scanf()` for reading strings, integers, and floats.
4. **Output Formatting:** Use `printf()` to format and print the details.

## Step-by-Step Guide

Here’s a step-by-step breakdown of the code to meet the above requirements:

#### Step 1: Includes and Macro Definition

First, we'll write our `#include` and `#define` statements.

```c
#include <stdio.h>
#include <string.h>
#define NEW_STUDENT { "", 0, 0.0f }
```

- `#include <stdio.h>` - Provides the standard input and output functions.
- `#include <string.h>` - Used for string manipulation functions (though not directly used here, it’s included for potential future needs).
- `#define NEW_STUDENT { "", 0, 0.0f }` - A macro to initialize the `Student` structure with default values. It sets the name to an empty string, student number to `0`, and fees paid to `0.0`.

#### Step 2: Structure Declaration

Then, we'll declare a `Student` structure.

```c
// Student structure type declaration
struct Student {
    char name[100];
    int student_number;
    float fees_paid;
};

```

- Defines a `Student` structure with three fields: `name`, `student_number`, and `fees_paid`.

#### Step 3: Variable Initialization

Now, let's begin writing our `main()` function.

```c
int main() {
    // Declare structure variable with default initialization
    struct Student stu1 = NEW_STUDENT;
```

- Declare and initialize `stu1` using the macro `NEW_STUDENT`.

#### Step 4: Reading Data

We'll ask the user for student information.

```c
    // Read student details from user
    printf("Enter student name: ");
    scanf("%99[^\n]", stu1.name); // Read a string with spaces up to 99 characters or until newline

    printf("Enter student number: ");
    scanf("%d", &stu1.student_number);

    printf("Enter fees paid: ");
    scanf("%f", &stu1.fees_paid);
```

- `scanf("%99[^\n]", stu1.name)` reads up to 99 characters or until a newline character is encountered. This format specifier allows for spaces in the input.
- We'll use `scanf()` to input the student number and fees.

#### Step 5: Printing Details

Finally, we'll print out the student information:

```c
    // Print student details
    printf("\n\nStudent details:\n");
    printf("Name: %s\n", stu1.name);
    printf("Student Number: %d\n", stu1.student_number);
    printf("Fees Paid: %.2f\n", stu1.fees_paid);

    return 0;
}
```

- Display the student’s details with formatted output.

Given the following input:

```console
Enter student name: Richard
Enter student number: 101
Enter fees paid: 1500.99
```

We should see the following output:

```console
Student details:
Name: Richard
Student Number: 101
Fees Paid: 1500.99
```

## Conclusion

In this activity, we explored the practical application of structures in C for managing student data. We began by defining a `Student` structure to organize related information such as name, student name, and fees. We then learned how to create and initialize individual student records, demonstrating the basics of working with structure variables. The activity progressed to more advanced topics, including reading student data from user input and handling multiple student records.
