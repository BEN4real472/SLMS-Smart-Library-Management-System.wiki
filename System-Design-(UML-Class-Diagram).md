2. Create a Class Diagram

2.1 Introduction

A class diagram is a fundamental modelling tool used in object-oriented software design. It visually represents the structure of a system by illustrating classes, their attributes, methods, and the relationships between them. Class diagrams help developers understand how different components of a system interact and support the design of modular and maintainable software systems (Sommerville 2016).

The Smart Library Management System (SLMS) uses a UML class diagram to model the relationships between the major components of the library system, including users, books, and library rules.

2.2 UML Class Diagram

Below is the UML class diagram representing the structure of the Smart Library Management System.



<div align="center">

<a href="https://github.com/user-attachments/assets/82b4235d-5eb4-4631-8b9b-b9c5b97465d6" target="_blank">
  <img width="800" alt="SLMS UML Class Diagram" src="https://github.com/user-attachments/assets/82b4235d-5eb4-4631-8b9b-b9c5b97465d6" />
</a>

<br>
Click the diagram to view full size

</div>
2. System Overview – Smart Library Management System (SLMS)

The Smart Library Management System (SLMS) is designed using object-oriented principles to manage library users, books, borrowing processes, and library policies. The system consists of several interacting classes that together support the core operations of a library.

The design emphasizes inheritance, encapsulation, and polymorphism, allowing the system to be modular, maintainable, and easily extendable.

Core Classes
User (Parent Class)

The User class represents the base class for all users in the system.
It contains common attributes shared by all user types, including:

userId

name

email

password

The class also defines basic system behaviours such as:

login()

logout()

displayDashboard()

The displayDashboard() function is designed to be overridden by subclasses to provide role-specific behaviour.

Member (Child Class)

The Member class inherits from the User class and represents registered library members who can borrow and reserve books.

Members maintain a list of borrowed books and are able to perform the following operations:

borrowBooks() – borrow available books

returnBooks() – return borrowed books

reserveBooks() – reserve unavailable books

displayDashboard() – display the member interface

Members are restricted by system rules, including the maximum number of books they can borrow at once.

Librarian (Child Class)

The Librarian class also inherits from the User class and represents staff responsible for managing library resources.

Librarians have privileges to:

addBook() – add new books to the system

updateBook() – modify existing book information

removeBook() – remove books from the library

generateReport() – generate reports on library activity

displayDashboard() – display the librarian interface

Administrator (Child Class)

The Administrator class inherits from the User class and is responsible for managing the overall library system and enforcing policies.

Administrators can:

addMember() and removeMember()

addLibrarian() and removeLibrarian()

setBorrowLimit() – modify the maximum number of books a member can borrow

setLatePenalty() – update the late penalty rules

displayDashboard() – display the administrator interface

Supporting Classes
Book

The Book class represents individual books stored in the library system.

Each book contains information including:

bookId

title

author

status

dueDate

The status attribute indicates whether a book is Available, Borrowed, or Reserved.

The class also provides methods for retrieving and updating book information, including:

getStatus()

setStatus()

setDueDate()

getDueDate()

LibraryRules

The LibraryRules class manages system constraints and borrowing policies.

This class stores important rule parameters such as:

borrowLimit

latePenaltyPerDay

Administrators can modify these values using setter methods.
This design ensures that library policies are maintained separately from the core system logic.

LibrarySystem

The LibrarySystem class acts as the central controller of the system.
It maintains collections of:

library members

books

system rules

The class is responsible for coordinating system operations, including:

searchBook() – search books by title or author

processBorrow() – handle book borrowing requests

processReturn() – handle book returns

This design allows the system to manage interactions between users, books, and rules in a structured way.

Object-Oriented Design Principles
Inheritance

Inheritance is implemented through the User class hierarchy:

User
 ├── Member
 ├── Librarian
 └── Administrator

This allows shared attributes and behaviours to be defined once and reused across subclasses.

Encapsulation

All class attributes are declared as private or protected, ensuring that internal data cannot be modified directly from outside the class.

Instead, controlled access is provided through public methods, improving data security and system reliability.

Polymorphism

Polymorphism is demonstrated through the method:

displayDashboard()

Each subclass provides its own implementation of this function, allowing the system to display different dashboards depending on the user role.

Summary

The Smart Library Management System uses object-oriented design to structure the system into logical components. By separating responsibilities across classes such as User, Member, Librarian, Administrator, Book, LibrarySystem, and LibraryRules, the system achieves modularity and maintainability while enforcing key library policies such as borrowing limits and reservation expiration.
