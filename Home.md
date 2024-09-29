# Welcome to the pynode wiki!
This wiki explains how to use PyNode, new features, etc.
## About PyNode
This PyNode is a python-based programming language. The syntax is similar to python and js.
## PyNode grammar
Grammar Components
Variable Declaration

Variables are declared using the let, const, and var keywords.
Example: let x = 10
A variable named x is declared and assigned the value 10.
Conditional Statements

Conditional branching is performed with if statements. If the condition is met, the corresponding block is executed.
Example: if x { ... }
If x equals true, the code in {} is executed.
Repeating Statements

Processes each item in a collection in turn in a for loop.
Example: for item in collection { ... }
For each item in the collection, the code in {} is executed.
Output

Print values using print or console.log.
Example: print x
The value of x is printed.
Tokenization
The program code is broken into tokens by the Lexer class. Tokenization uses regular expression patterns and corresponds to the following elements
Keywords (let, const, if, for, print, etc.)
Variable names, numbers, string literals
Operators and symbols (=, +, (), {}, ;, etc.)
Abstract Syntax Tree (AST) Construction
The Parser class constructs an Abstract Syntax Tree (AST) from a sequence of tokens, which represents the structure of the program and is used at runtime.
Code such as let x = 10 is added to the AST as a node that assigns 10 to the variable x.
Interpreter
The Interpreter class traverses the AST and executes the program. It interprets each node and handles storage of variable values, conditional branches, and loops.
The variable_assignment node assigns a value to a variable.
The print node prints out the specified variable or value.
GUI (Graphical User Interface)
A simple GUI application using Tkinter is provided to execute code based on commands entered by the user.
Entering the start <filename> command executes the code for the specified filename.
Only files with a .pn extension are valid.

## Changes in each version
### version 1
This version is the first PyNode version. It works very slowly.
### version 2
This version is the second version of PyNode. It's a little faster.
### version 3
This version is now 1000x faster.
### version 4
This version is now 2000x faster.
### version 5
This version now uses multithreading and runs more efficiently.
### version 6
This version uses GPU and CPU, and also uses multithreading, reducing memory usage by 1/1000.