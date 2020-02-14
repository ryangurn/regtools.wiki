# Software Requirements Specification
|Authors|Key|
|---|---|
|Ryan Gurnick|rg|
|Joseph Goh|jg|
|Samuel Lundquist|sl|
|Mason Sayyadi|ms|
|Owen McEvoy|om|

## SRS Revision History
|Date|Author|Description|
|---|---|---|
|02/13/2020|om|created initial document|
|02/13/2020|om/jg|created first version of the Concept of Operations|
|02/13/2020|jg|added more operational scenarios|

## The Concept of Operations

### Current System or Situation
To register for classes at the University of Oregon, CIS students must do so through the University's website, DuckWeb. Students may also use Schedule Builder, which allows them to select classes and view their prospective schedules in an easy and simple way. Once the student sees a schedule that they like, they can send the selected schedule to DuckWeb. Once the schedule is loaded into DuckWeb and the student is eligible for registration, the student can register for classes. 

### Justification for a New System
In order to determine which classes to select for the next term a CIS student must thoroughly review the CIS departments _Degree Overview_ which can be time consuming and overwhelming. If the student desires assistance, they can schedule a meeting with an academic advisor which, in some instances, can take up to two weeks. Class registration typically takes place during a time where students are stressed out from working on final projects and preparing for finals. 

### Operational Features of the Proposed System
The system, r3gT0Ols, is being created with the intent of providing CIS students with quick and reliable assistance during registration periods. The system determines which requirements the student has not completed such as remaining core classes, upper division electives, or other required courses. The system also comes with functionality such as notifying the student when they are eligible for registration and when a previously full class now has an opening. Furthermore, the system will only suggest classes that the student is actually eligible for, unlike schedule builder. 

### User Classes
The target user for r3gT0Ols is CIS students at the University of Oregon, although it has the potential to be expanded to other majors as well as educational institutions. 
* r3gT0Ols is to be designed under the assumption that the students want the system to be fast, easy to use, and reliable so that there are no issues pertaining to the student's registration 
* * The student has to be a current CIS student at the UO with a minimum of 1 quarter left in the major.
* * The student has to be able to get a current copy of their unofficial transcript in order for the software to accurately create a possible schedule for them.   
* Developers and Administrators will have access to a _Test Mode_ where they can check for bugs and test out new features. 
* * This developer mode would be a configuration that system administrators and developers could use to change any aspect of the program. 

### Modes of Operation
The student use mode will be the primary mode of operation, providing the student with relevant information pertaining to the suggested classes. Student mode would be in charge of creating the schedule for the student through the schedule builder functionality. The student would also have an information view that the student can use to browse all of the credit/course/time information for the available courses.

The testing mode will be used solely by Developers and Administrators for testing new features and bug checking during development. It will be its own configuration, and will contain a UI that can be easily used by developers and with administers to make changes. This can change settings in the parser as well as what links that are going to be accessed when building the schedules.   
 
###  Operational Scenarios (Also Known as “Use Cases”)

#### Case A: First launch

**Preconditions:** A CIS student at the University of Oregon has logged in to DuckWeb and have downloaded their unofficial transcript in HTML format. 

1. The user launches r3gT0Ols for the first time.
2. The system performs initial information scraping to build a database of courses.
3. The system prompts the user to import their transcript file and the user does so.
3. The system processes the file, generating a user profile that stores their course history and major/degree progress.
4. The user is now ready to use all functionality of the system.

**Postconditions:** The student's data is loaded into the system and readily available upon the next use

#### Case B: Adding courses to the watchlist

**Preconditions:** The student knows which courses they wish to monitor for future registration.

1. The user launches r3gT0Ols and clicks on the 'add courses' button.
2. The system displays a list of courses for students to add to the watchlist.
3. The user may also manually type in a course code (e.g. CIS-422) or CRN (e.g. 21815) to add it.
4. The user exits the 'add courses' interface.

**Postconditions:** The system is now constantly monitoring courses on the watchlist for changes in availability.
 
#### Case C: Importing a new transcript

**Preconditions:** The student has finished new courses since first importing their unofficial transcript and has manually downloaded it in HTML format from Duckweb.

1. The user launches r3gT0Ols, clicks on the 'import transcript' button, and chooses the file.
2. The system reads the file and updates the user profile as appropriate (e.g. adding to their course history, checking off major requirements, etc.)
3. The user may now use the program with up-to-date information for degree roadmaps and course recommendations.

**Postconditions:** The student's data is updated and ready for future use with all system functions.

#### Case D: Class availability notifications

**Preconditions:** The student has added courses to the waitlist for monitoring.

1. The user launches r3gT0Ols and leaves it open.
   * [optional requirement] The user may also enable an option to have r3gT0Ols always be running in the background.
2. r3gT0Ols periodically checks classes.uoregon.edu, updating its course database with the latest availability information.
3. When a class that is on the watchlist meets the following conditions, the system will alert the user with a notification on their device/via email.
  * A course has become full and no longer has any seats open for registration
  * The number of open seats in a course has fallen to a specified threshold
  * A course has become available again when it was previously full (due to added seats or students dropping)
4. The student may open Duckweb to act on the alert (or know that one of their options have been eliminated).

**Postconditions:** r3gT0Ols continues to monitor for changes in availability of courses in the watchlist unless the system is aborted or courses are removed from the watchlist.

#### Case E: Viewing major/degree progress and potential roadmaps

**Preconditions:** The student has imported an up-to-date transcript to the system ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch)/[Case C](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-c-importing-a-new-transcript)).

1. The user launches r3gT0Ols and clicks on the 'degree roadmap' button.
2. The system initially displays a list of CIS degree requirements that have been met and are yet to be met by the user.
3. The user clicks on the 'create roadmap' button, and the system asks the user to input conditions and constraints such as term to graduate by, maximum number of major courses per term, etc.
4. The system, using the conditions that were input and existing profile data, generates multiple potential roadmaps for the student containing courses that the student will need to take and which terms they should be able to take them. (Information on which courses are offered during which term will be predicted using past data and may not be accurate.)
5. The student may copy down a roadmap that looks ideal to them and/or add courses to their watchlist from the displayed roadmap.

**Postconditions:** The generated roadmaps are saved by the system until new roadmaps with updated data or different constraints are generated.

## Specific Requirements

### External Interfaces (Inputs and Outputs)

### Functions

### Usability Requirements

### Performance Requirements

### Software System Attributes

##  References

##  Acknowledgements
