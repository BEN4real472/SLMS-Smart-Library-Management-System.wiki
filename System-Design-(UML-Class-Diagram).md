2. Create a Class Diagram

2.1 Introduction

A class diagram is a fundamental modelling tool used in object-oriented software design. It visually represents the structure of a system by illustrating classes, their attributes, methods, and the relationships between them. Class diagrams help developers understand how different components of a system interact and support the design of modular and maintainable software systems (Sommerville 2016).

The Smart Library Management System (SLMS) uses a UML class diagram to model the relationships between the major components of the library system, including users, books, and library rules.




2.2 UML Class Diagram

Below is the UML class diagram representing the structure of the Smart Library Management System.

<div align="center"> <a href="https://github.com/user-attachments/assets/82b4235d-5eb4-4631-8b9b-b9c5b97465d6" target="_blank"> <img width="800" alt="SLMS UML Class Diagram" src="https://github.com/user-attachments/assets/82b4235d-5eb4-4631-8b9b-b9c5b97465d6"> </a> </div>

Figure 1: UML Class Diagram for the Smart Library Management System


2.3 Class Structure

The SLMS is designed using several classes that represent the key entities in the library system.

User Class

The User class acts as the base class representing all users of the system. It contains common attributes such as user ID, name, email, and password. This class provides shared functionality that can be reused by specialised user roles.

Member Class

The Member class represents library members who interact with the system to borrow, return, and reserve books. Members can also access a dashboard that displays their current activities within the library system.

Librarian Class

The Librarian class represents library staff responsible for managing book records and assisting members. Librarians can add, update, and remove books from the system.

Administrator Class

The Administrator class is responsible for managing system operations, including maintaining system rules and overseeing user management.

Book Class

The Book class represents library books stored within the system. Each book contains attributes such as a book identifier, title, author, status, and due date. This class allows the system to track the availability and borrowing status of each book.

LibraryRules Class

The LibraryRules class manages operational policies such as borrowing limits, reservation periods, and late return penalties. Separating these rules into a dedicated class allows the system to modify policies without affecting the core system logic.

LibrarySystem Class

The LibrarySystem class controls the overall operation of the system, including system start-up, rule display, user dashboards, and system shutdown.
