# Functional Requirements

The Smart Library Management System supports the following functions:

• Users must be able to log into the system.

• Members can borrow books from the library.

• Members can return borrowed books.

• Members can reserve books that are currently unavailable.

• Members can borrow up to 5 books at a time.

• Reservations expire after 3 days if the book is not collected.

• Librarians can add new books to the system.

• Librarians can remove books from the system.

• Librarians can update book information.

• Administrators can manage user accounts.

• Administrators can monitor overall system activity.


Functional Requirements

The Smart Library Management System (SLMS) provides a partial object-oriented implementation of a library service that supports user management, book management, and borrowing operations.

The system shall provide the following functions:

User Authentication

Users must be able to log in and log out of the system.

Each user will access a role-specific dashboard.

User Roles
The system supports three types of users:

Member – can borrow, return, and reserve books.

Librarian – can add, update, remove books and generate reports.

Administrator – manages members, librarians, and system rules.

Book Management

Books must be stored in the system with attributes including:

book ID

title

author

status

due date

Librarians can update book information.

Book Search

The system must allow users to search for books by title or author.

Borrowing Books

Members can borrow books that are marked as Available.

The system records the due date when a book is borrowed.

Returning Books

Members must be able to return borrowed books.

The system updates the book status to Available after return.

Reservation of Books

Members can reserve books that are currently unavailable.

Reservations will automatically expire after three days if the book is not collected.

Library Rules Management

The Administrator can update borrowing limits and late penalty rules through the LibraryRules class.

System Constraints

The SLMS system enforces the following operational constraints:

• Borrow Limit:
Members can borrow a maximum of five books at one time.

• Reservation Expiry:
Reservations automatically expire after three days if the book is not collected.

• Late Penalty:
A late penalty may be applied per day if a borrowed book is returned after the due date.

These rules are managed through the LibraryRules class to ensure that system policies can be updated without modifying the core system logic.

Non-Functional Requirements

The system design must demonstrate key Object-Oriented Programming principles:

Inheritance

The User class acts as the parent class, while Member, Librarian, and Administrator inherit from it.

Encapsulation

All class attributes are kept private or protected and accessed through public methods.

Polymorphism

The method displayDashboard() is overridden in each subclass to provide role-specific behaviour.

Maintainability

The system is structured using multiple classes to ensure modularity and ease of future expansion.

References

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley.

Larman, C. (2004). Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design. Prentice Hall.

Sommerville, I. (2016). Software Engineering (10th Edition). Pearson.