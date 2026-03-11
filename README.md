Data Structures Library

A Java project implementing fundamental data structures from scratch using generics, without relying on the Java Collections Framework.

This project is intended to strengthen understanding of core data structures, algorithmic behavior, and software engineering practices such as testing and modular project design.

Implemented

ArrayStack
An array-based implementation of a stack supporting:

push

pop

peek

size

isEmpty

Planned

The following data structures will be implemented next:

Queue

Singly Linked List

Hash Map

Binary Search Tree

Project Structure
src
 ├ main
 │   └ java
 │       └ com/thomas/datastructures
 │           ├ stack
 │           │   └ ArrayStack.java
 │           └ Main.java
 │
 └ test
     └ java
         └ com/thomas/datastructures
             └ stack
                 └ ArrayStackTest.java
Tech Stack

Java

Maven

JUnit (for testing)

Git

Running the Project

Run tests with Maven:

mvn test

Or run the demo:

Main.java
Goals of the Project

Implement common data structures from scratch

Understand internal memory structures and algorithmic complexity

Practice clean code and modular design

Gain experience with testing and build tooling

Author

Thomas

Future Improvements

Additional data structures

More comprehensive test coverage

Performance benchmarking

