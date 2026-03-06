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