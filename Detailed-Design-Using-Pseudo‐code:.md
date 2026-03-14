## 3. Provide Detailed Design Using Pseudocode

## 3.1 Introduction

Before implementing a software system, developers often design the system logic using pseudocode. Pseudocode is a structured representation of program logic that resembles programming syntax but remains independent of a specific programming language. It helps developers plan algorithms, identify logical errors, and clearly communicate system behaviour before implementation (Pressman and Maxim 2020).

For the Smart Library Management System (SLMS), pseudocode is used to describe the behaviour of key classes and the overall system workflow.

## 3.2 Pseudocode for LibrarySystem Class

The LibrarySystem class controls the main operations of the library system, including system start-up, displaying system information, and system shutdown.

## CLASS LibrarySystem

FUNCTION startSystem()

    DISPLAY "Smart Library Management System Starting..."

END FUNCTION

FUNCTION displaySystemStatus()

    DISPLAY "Library System Running Successfully"

END FUNCTION

FUNCTION shutdownSystem()

    DISPLAY "System Shutting Down..."

END FUNCTION

END CLASS

## 3.3 Pseudocode for LibraryRules Class

The LibraryRules class stores the operational rules of the library such as borrowing limits and reservation periods.


## CLASS LibraryRules

VARIABLE borrowLimit = 5

VARIABLE reservationDays = 3

FUNCTION displayRules()

    DISPLAY "Maximum books allowed:", borrowLimit
    DISPLAY "Reservation expiry period:", reservationDays

END FUNCTION

END CLASS


## 3.4 Pseudocode for Member Class

The Member class represents a library user who can borrow, return, and reserve books.

CLASS Member INHERITS User

FUNCTION memberDisplayDashboard()

    DISPLAY "Member Dashboard"
    DISPLAY "1. Borrow Book"
    DISPLAY "2. Return Book"
    DISPLAY "3. Reserve Book"

END FUNCTION

END CLASS

## 3.5 Pseudocode for Librarian Class

The Librarian class allows library staff to manage books stored within the system.

CLASS Librarian INHERITS User

FUNCTION librarianDisplayDashboard()

    DISPLAY "Librarian Dashboard"
    DISPLAY "1. Add Book"
    DISPLAY "2. Update Book"
    DISPLAY "3. Remove Book"

END FUNCTION

END CLASS

## 3.6 Pseudocode for Administrator Class

The Administrator class manages system-level operations and policies.

CLASS Administrator INHERITS User

FUNCTION adminDisplayDashboard()

    DISPLAY "Administrator Dashboard"
    DISPLAY "1. Manage Users"
    DISPLAY "2. Update Library Rules"
    DISPLAY "3. Monitor System"

END FUNCTION

END CLASS

## 3.7 Main Program Pseudocode

The main program coordinates the interaction between all system classes.

BEGIN PROGRAM

DISPLAY "Smart Library Management System Starting..."

CREATE LibrarySystem object

CALL startSystem()

CREATE LibraryRules object

CALL displayRules()

CREATE Member object

CALL memberDisplayDashboard()

CREATE Librarian object

CALL librarianDisplayDashboard()

CREATE Administrator object

CALL adminDisplayDashboard()

CALL displaySystemStatus()

CALL shutdownSystem()

END PROGRAM

## 3.8 Design Rationale

The pseudocode structure reflects the object-oriented design of the Smart Library Management System. Each class is responsible for a specific set of operations, which promotes modular system architecture and improves maintainability. Object-oriented design techniques such as class decomposition and modularity help simplify system complexity and support scalable software development (Sommerville 2016).


## References

Gamma, E., Helm, R., Johnson, R. and Vlissides, J. 1994, Design Patterns: Elements of Reusable Object-Oriented Software, Addison-Wesley, Boston.

Pressman, R.S. and Maxim, B.R. 2020, Software Engineering: A Practitioner’s Approach, 9th ed., McGraw-Hill Education, New York.

Sommerville, I. 2016, Software Engineering, 10th ed., Pearson Education Limited, Harlow.