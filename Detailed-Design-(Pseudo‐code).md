Overview

The following pseudo-code describes the logical design of the Smart Library Management System (SLMS).
Each class function is represented in a simplified algorithmic format to illustrate how the system operates before implementation in C++.

The design follows object-oriented principles, including inheritance, encapsulation, and modular system structure.

1. User Class (Base Class)

The User class represents the base class for all system users.

Constructor

FUNCTION User(id, name, email, password)

    SET userId ← id
    SET userName ← name
    SET userEmail ← email
    SET userPassword ← password

END FUNCTION

Login

FUNCTION login()

    DISPLAY "User logged in successfully"
    RETURN true

END FUNCTION

Logout

FUNCTION logout()

    DISPLAY "User logged out"
END FUNCTION

Display Dashboard

FUNCTION displayDashboard()

    DISPLAY "User Dashboard"

END FUNCTION



2. Member Class (Derived from User)

The Member class represents library members who can borrow and return books.

Constructor

FUNCTION Member(id, name, email, password)

    CALL User constructor

END FUNCTION

Borrow Book

FUNCTION borrowBook(bookId)

    DISPLAY "Borrowing book with ID: " + bookId

END FUNCTION

Return Book

FUNCTION returnBook(bookId)

    DISPLAY "Returning book with ID: " + bookId

END FUNCTION

Search Book

FUNCTION searchBook(title)

    DISPLAY "Searching for book titled: " + title

END FUNCTION

Member Dashboard

FUNCTION memberDisplayDashboard()

    DISPLAY "Member Dashboard"

END FUNCTION


3. Librarian Class (Derived from User)

The Librarian class manages books and library records.

Constructor

FUNCTION Librarian(id, name, email, password)

    CALL User constructor

END FUNCTION

Add Book

FUNCTION addBook(bookId)

    DISPLAY "Adding book with ID: " + bookId

END FUNCTION

Update Book

FUNCTION updateBook(bookId)

    DISPLAY "Updating book with ID: " + bookId

END FUNCTION

Remove Book

FUNCTION removeBook(bookId)

    DISPLAY "Removing book with ID: " + bookId

END FUNCTION

Generate Report

FUNCTION generateReport()

    DISPLAY "Generating library report"

END FUNCTION



4. Administrator Class (Derived from User)

The Administrator class manages system users and system monitoring.

Constructor

FUNCTION Administrator(id, name, email, password)

    CALL User constructor

END FUNCTION

Add User

FUNCTION addUser(userId)

    DISPLAY "Adding user with ID: " + userId

END FUNCTION

Remove User

FUNCTION removeUser(userId)

    DISPLAY "Removing user with ID: " + userId

END FUNCTION

Update User

FUNCTION updateUser(userId)

    DISPLAY "Updating user with ID: " + userId

END FUNCTION

Generate System Report

FUNCTION generateSystemReport()

    DISPLAY "Generating system report"

END FUNCTION


5. Book Class

The Book class represents a library book and its availability status.

Constructor

FUNCTION Book(id, title, author)

    SET bookId ← id
    SET bookTitle ← title
    SET bookAuthor ← author
    SET status ← "Available"

END FUNCTION

Get Status

FUNCTION getStatus()

    RETURN status

END FUNCTION

Set Status

FUNCTION setStatus(newStatus)

    SET status ← newStatus

END FUNCTION


6. LibraryRules Class

The LibraryRules class defines borrowing policies.

Constructor

FUNCTION LibraryRules()

    SET borrowLimit ← 5
    SET reservationExpiryDays ← 3

END FUNCTION

Display Rules

FUNCTION displayRules()

    DISPLAY "Maximum borrow limit = 5 books"
    DISPLAY "Reservation expires after 3 days"

END FUNCTION


7. LibrarySystem Class

The LibrarySystem class controls the main system operations.

Constructor

FUNCTION LibrarySystem()

    DISPLAY "Library System Initialized"

END FUNCTION

Start System

FUNCTION startSystem()

    DISPLAY "Starting Smart Library Management System"

END FUNCTION

Shutdown System

FUNCTION shutdownSystem()

    DISPLAY "Shutting down library system"

END FUNCTION

Display System Status

FUNCTION displaySystemStatus()

    DISPLAY "System running normally"

END FUNCTION


8. Main Program

The main program controls the execution of the system.

START PROGRAM

DISPLAY "Smart Library Management System Starting"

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


Object-Oriented Principles Demonstrated

Inheritance

Member, Librarian, and Administrator inherit from the User class.

Encapsulation

Class attributes are protected or private and accessed through member functions.


Polymorphism

Different user types override their own dashboard or role-specific functions.