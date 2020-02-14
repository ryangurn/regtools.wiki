# SRS
|Authors|Key|
|---|---|
|Ryan Gurnick|RG|
|Joseph Goh|JG|
|Samuel Lundquist|SL|
|Mason Sayyadi|MS|
|Owen McEvoy|OM|

## SRS Revision History
|Date|Author|Description|
|---|---|---|
|2020-02-13|OM|created initial document|
|2020-02-13|OM/JG|created first version of the Concept of Operations|

## The Concept of Operations

### Current System or Situation
To register for classes at the University of Oregon, CIS students must do so through the University's website, DuckWeb. Students may also use Schedule Builder, which allows them to select classes and view their prospective classes in an easy and simple way. Once the student sees a schedule that they like, they can send the selected schedule to DuckWeb. Once the schedule is loaded into DuckWeb and the student is eligible for registration, the student can register for classes. 

### Justification for a New System
In order to determine which classes to select for the next term a CIS student must thoroughly review the CIS departments _Degree Overview_ which can be time consuming and overwhelming. If the student desires assistance, they can schedule a meeting with an academic advisor which, in some instances, can take up to two weeks. Furthermore, class registration typically takes place during a time where students are stressed out from working on final projects and preparing for finals. 

### Operational Features of the Proposed System
The system, regTools, is being created with the intent of providing CIS students with quick and reliable assistance during registration periods. The system determines which requirements the student has not completed such as remaining core classes, upper division electives, or other required courses. The system also comes with functionality such as notifying the student when they are eligible for registration and when a previously full class now has an opening. 
### User Classes
The target user for regTools is CIS students at the University of Oregon, although it has the potential to be expanded to other majors as well as educational institutions. 
* regTools is to be designed under the assumption that the students want the system to be fast, easy to use, and reliable so that there are no issues pertaining to the student's registration 
* Developers and Administrators will have access to a _Test Mode_ where they can check for bugs and test out new features

### Modes of Operation
The student use mode will be the primary mode of operation, providing the student with relevant information pertaining to the suggested classes. The testing mode will be used solely by Developers and Administrators for testing new features and bug checking during development.  
###  Operational Scenarios (Also Known as “Use Cases”)

#### Case A: First Launch

**Preconditions:** A CIS student at the University of Oregon has logged in to DuckWeb and have downloaded their unofficial transcript in HTML format. 

1. The user launches r3gT0Ols for the first time.
2. The system performs initial information scraping to build a database of courses.
3. The system prompts the user to import their transcript file and the user does so.
3. The system processes the file, generating a user profile that stores their course history and major/degree progress.
4. The user is now ready to use all functionality of the system.

**Postconditions:** The students data is loaded into the system and readily available upon the next use

#### Case B: Adding Courses to Watchlist

**Preconditions:** The student knows which courses they wish to monitor for future registration.

1. The user launches r3gT0Ols and clicks on the 'add courses' button.
2. The system displays a list of courses for students to add to the watchlist.
3. The user may also manually type in a course code (e.g. CIS-422) or CRN (e.g. 21815) to add it.
4. The user exits the 'add courses' interface.

**Postconditions:** The system is now constantly monitoring courses on the watchlist for changes in availability.
 

## Specific Requirements

### External Interfaces (Inputs and Outputs)

### Functions

### Usability Requirements

### Performance Requirements

### Software System Attributes

##  References

##  Acknowledgements
