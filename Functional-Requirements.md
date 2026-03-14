## 1. Establish a Set of Requirements

## 1.1 Introduction

The Smart Library Management System (SLMS) is designed as a partial software solution that supports the management of library users, books, and borrowing activities. Establishing clear system requirements is a fundamental stage in software engineering because it defines the services the system must provide and the constraints under which it must operate. Well-structured requirement specifications help ensure that software systems meet both user needs and organisational objectives (Sommerville 2016).

The requirements for the SLMS are divided into functional requirements, which describe the services provided by the system, and non-functional requirements, which describe the quality attributes and operational constraints of the system.

## 1.2 System Actors

The system supports three main types of users, referred to as **actors** within the system.

| Actor | Description |
|------|-------------|
| Member | A library user who can borrow, return, and reserve books. |
| Librarian | A staff member responsible for managing book records and assisting members. |
| Administrator | A system administrator responsible for managing users and library rules. |

## 1.3 Functional Requirements

Functional requirements describe the specific services that the Smart Library Management System must provide.

## User Authentication

Users must be able to log into the system using their account credentials. After authentication, each user will access a role-specific dashboard depending on their assigned role.

## Book Management

The system must maintain records for books stored within the library. Each book contains attributes such as a book identifier, title, author, status, and due date. Librarians are responsible for adding new books, updating book information, and removing books from the system.

## Book Search

Users must be able to search for books by title or author in order to check availability.

## Borrowing Books

Members must be able to borrow books that are currently marked as Available. When a book is borrowed, the system records the borrowing date and generates a due date.

## Returning Books

Members must be able to return borrowed books. Once returned, the system updates the book status to Available.

## Reservation of Books

Members must be able to reserve books that are currently unavailable. If the reserved book becomes available, the member can collect the book before the reservation expires.

## Library Rules Management

The system must enforce library policies through the LibraryRules class. Administrators may update borrowing limits and penalty rules when required.

Clearly defined functional requirements ensure that system behaviour aligns with the intended services and objectives of the software system (Pressman and Maxim 2020).

## 1.4 System Constraints

The Smart Library Management System must operate under several operational constraints.

| Constraint | Description |
|------------|-------------|
| Borrow Limit | Members can borrow a maximum of five books at one time. |
| Reservation Expiry | Book reservations automatically expire after three days if not collected. |
| Late Penalty | A late penalty may be applied if a book is returned after the due date. |

These constraints are managed through the LibraryRules class to allow policies to be modified without altering the core system structure.

## 1.5 Non-Functional Requirements

Non-functional requirements describe the quality characteristics that the system must satisfy.

### Usability

The system must provide a simple console-based interface that allows users to interact with the system easily.

### Maintainability

The system must be designed using object-oriented programming principles, allowing individual classes to be modified or extended without affecting the entire system.

### Reliability

The system must respond consistently to user actions such as displaying dashboards, enforcing rules, and managing book records.

### Modularity

The system is structured using multiple classes including User, Member, Librarian, Administrator, Book, LibraryRules, and LibrarySystem, ensuring clear separation of responsibilities and supporting system scalability.

Object-oriented design principles promote modularity and reuse of software components, making systems easier to maintain and extend (Gamma et al. 1994).

## References

Gamma, E., Helm, R., Johnson, R. and Vlissides, J. 1994, Design Patterns: Elements of Reusable Object-Oriented Software, Addison-Wesley, Boston.

Pressman, R.S. and Maxim, B.R. 2020, Software Engineering: A Practitioner’s Approach, 9th ed., McGraw-Hill Education, New York.

Sommerville, I. 2016, Software Engineering, 10th ed., Pearson Education Limited, Harlow.