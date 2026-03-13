## 5.1 Introduction

Testing is an essential stage of the software development process. It ensures that the system behaves as expected and that the implemented functionality satisfies the defined requirements. A structured test strategy helps identify potential defects and verifies that system components interact correctly (Myers, Sandler and Badgett 2011).

The Smart Library Management System (SLMS) was tested using manual functional testing through the console interface. The testing process focused on verifying system start-up, dashboard functionality for different user roles, and system shutdown procedures.

## 5.2 Testing Approach

The testing strategy for the SLMS focuses on validating the following system operations:

System initialisation

Display of library rules

Member dashboard functionality

Librarian dashboard functionality

Administrator dashboard functionality

System shutdown behaviour

Each test case verifies whether the system produces the expected output when a particular function is executed.

<html>
<body>
<!--StartFragment--><h2 data-section-id="btfib2" data-start="1492" data-end="1515">5.3 Test Environment</h2>
<p data-start="1517" data-end="1580">The SLMS was developed and tested in the following environment.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
 

| Component | Description |
|-----------|-------------|
| Programming Language | C++ |
| Development Environment | Microsoft Visual Studio |
| Compiler | MSVC (Visual Studio C++ Compiler) |
| Operating System | Windows 11 |

This environment ensures that the system can be compiled and executed correctly within a standard development platform.



</div></div><!--EndFragment-->
</body>
</html>





<html>
<body>
<!--StartFragment--><h2 data-section-id="3wh1mj" data-start="1933" data-end="1950">5.4 Test Cases</h2>
<p data-start="1952" data-end="2058">The following test cases were used to verify the correct behaviour of the Smart Library Management System.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
 

| Test Case | Description | Expected Result |
|-----------|-------------|----------------|
| System Initialisation | Start the library system | System displays start-up message |
| Display Library Rules | Execute the LibraryRules function | Library rules displayed correctly |
| Member Dashboard | Access the member interface | Member dashboard menu displayed |
| Librarian Dashboard | Access the librarian interface | Librarian dashboard menu displayed |
| Administrator Dashboard | Access the administrator interface | Administrator dashboard menu displayed |
| System Shutdown | Close the system | System displays shutdown message |

## 5.5 Test Results

All test cases were executed successfully. The system correctly displayed the expected outputs for each user role and system function. The successful execution of these tests confirms that the implemented classes and system structure operate according to the defined requirements.


## References

Gamma, E., Helm, R., Johnson, R. and Vlissides, J. 1994, Design Patterns: Elements of Reusable Object-Oriented Software, Addison-Wesley, Boston.

Myers, G., Sandler, C. and Badgett, T. 2011, The Art of Software Testing, 3rd ed., John Wiley & Sons, Hoboken.

Pressman, R.S. and Maxim, B.R. 2020, Software Engineering: A Practitioner’s Approach, 9th ed., McGraw-Hill Education, New York.

Sommerville, I. 2016, Software Engineering, 10th ed., Pearson Education Limited, Harlow.