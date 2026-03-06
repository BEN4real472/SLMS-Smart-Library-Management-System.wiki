Overview

The following pseudo-code describes the behaviour of the main classes in the Smart Library Management System (SLMS). The pseudo-code represents the logical steps performed by each class method and the main program.

1. User Class (Base Class)

Constructor

FUNCTION User(id, name, email, password)

    SET userId = id
    SET userName = name
    SET userEmail = email
    SET userPassword = password
END FUNCTION

Login Function

FUNCTION login()

    DISPLAY "User logged in successfully"
    RETURN true

END FUNCTION

Logout Function

FUNCTION logout()

    DISPLAY "User logged out"

END FUNCTION

Display Dashboard

FUNCTION displayDashboard()

    DISPLAY "User Dashboard"

END FUNCTION