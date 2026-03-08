Test Strategy for Smart Library Management System (SLMS)
1. Overview

The test strategy for the Smart Library Management System (SLMS) is designed to verify that all functional requirements of the partial system operate correctly. The system will be tested using functional testing, unit testing, and integration testing to ensure that the various components of the system work individually and together as expected.

Testing will focus on verifying that the system correctly initializes, displays menus, processes user choices, and performs actions associated with the different user roles such as Member, Librarian, and Administrator.


2. Testing Approach

The testing strategy includes the following methods:

Unit Testing

Unit testing focuses on testing individual classes and methods in isolation to ensure that each component behaves as expected.

Examples of units tested:

LibrarySystem

LibraryRules

Member

Librarian

Administrator

Each class method such as startSystem(), displayRules(), and dashboard functions will be tested separately.

Integration Testing

Integration testing verifies that the classes interact correctly with one another.

Examples:

main.cpp interacting with LibrarySystem

Member class interacting with LibraryRules

Dashboard functions being called from the menu

Functional Testing

Functional testing ensures that the system meets its expected behavior from a user perspective.

Examples:

System startup messages

Menu display

Correct dashboard display based on user selection

System shutdown process


### 3. Test Environment

| Component | Description |
|-----------|-------------|
| Programming Language | C++ |
| IDE | Microsoft Visual Studio |
| Operating System | Windows 11 |
| Compiler | MSVC (Visual Studio C++ Compiler) |