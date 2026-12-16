# Assignment 1: Object-Oriented Student Management System

## A. Project Overview
This project is a console-based Student Management System built in Java to demonstrate core Object-Oriented Programming (OOP) principles. The program manages student profiles, calculates academic statistics, and models course enrollment using object composition and arrays.

It integrates fundamental Java concepts including data types, conditional statements, loops, arrays of objects, encapsulation with access modifiers, and static utility methods.

## B. Class Descriptions
* **`Student` Class:** Encapsulates student data using `private` fields (`name`, `id`, `major`, `gpa`, `credits`). Provides a parameterized constructor (initializing `gpa` to `0.0` and `credits` to `0`), getters and setters with input validation, and utility methods:
  * `addCredits(int c)` — safely increments earned credits.
  * `updateGPA(double newGPA)` — updates GPA within the valid `0.0–4.0` range.
  * `isHonors()` — checks if the student's GPA is `3.5` or higher.
  * `toString()` — returns a formatted summary of the student.
* **`Course` Class:** Demonstrates **composition** ("has-a" relationship) by maintaining an array of `Student` objects (`students[]`) alongside `courseName` and `instructor`. Includes bounds-checked `addStudent(Student s, int index)`, `courseAverageGPA()`, `highestCreditStudent()`, and `toString()`.
* **`Main` Class:** Serves as the driver program. It instantiates five `Student` objects, updates their records, assigns them to a `Course` instance, and processes the student array using static methods (`getTopStudent`, `countHonors`, `totalCredits`).

## C. Instructions to Compile and Run
Open a terminal in the `src` directory and run the following commands:

```bash
javac *.java
java Main
```

## D. Screenshots
### Program Output
![Program Output](docs/screenshots/output.png)

## E. Reflection Section
Through this assignment, I practiced structuring a Java application into modular classes and applying encapsulation to protect object state from invalid data (such as negative credits or out-of-range GPAs). Working with arrays of objects inside the `Course` class helped clarify how composition connects separate entities in OOP.

The main challenge was handling edge cases, such as `null` elements in partially filled arrays and index out-of-bounds checks when adding students to a course. Implementing proper validation and helper methods made the code cleaner, safer, and much easier to maintain.
