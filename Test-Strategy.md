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


| Test Case ID | Test Objective | Input | Expected Output | Actual Result | Status |
|--------------|---------------|-------|----------------|---------------|--------|
| TC01 | Verify that the system initializes correctly | Run the program | System displays startup message | "Smart Library Management System Starting..." displayed | Pass |
| TC02 | Verify that library rules are displayed | Select option 1 from menu | Reservation rule displayed | "Reservation expires after 3 days." | Pass |
| TC03 | Verify member dashboard display | Select option 2 | Member dashboard message displayed | "Displaying member dashboard..." | Pass |
| TC04 | Verify librarian dashboard display | Select option 3 | Librarian dashboard message displayed | "Displaying librarian dashboard..." | Pass |
| TC05 | Verify administrator dashboard display | Select option 4 | Administrator dashboard message displayed | "Displaying administrator dashboard..." | Pass |
| TC06 | Verify system exit | Select option 5 | System shutdown message displayed | "Shutting down Library System..." | Pass |


5. Expected Outcomes

The expected outcome of the testing process is to ensure that all system components operate as intended and that the system correctly responds to user inputs. Successful test results confirm that the system meets the functional requirements of the partial implementation.


6. Future Testing Considerations

Future enhancements to the system will require additional testing, including:

Book borrowing and returning

User authentication

Data storage and retrieval

Error handling and invalid input validation

