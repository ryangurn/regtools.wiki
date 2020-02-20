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
| 2/14/2020 | rg | moving changes over from gd |
| 2/15/2020 | om | modified Concept of Operations, began working on Specific Requirements |
| 2/18/2020 | jg | elaborated on input requirements according to SRS template |
| 2/19/2020 | ms | editing SRS document for language and consistency |
| 2/19/2020 | rg | adding to conOps, and changing 'transcript' to 'degree audit' |

## The Concept of Operations

### Current System or Situation
To register for classes at the University of Oregon, students must do so through the University's website, DuckWeb. Students may also use Schedule Builder, which allows them to select classes and view their prospective classes in an easy and simple way. Schedule builder does show course information for just the recent terms and does not attempt to provide any assistance with overall planning of courses based on major or minor selection. Schedule builder will strictly help a student develop their upcoming terms schedule. Once the student sees a schedule that they like, they can send the selected schedule to DuckWeb. Once the schedule is loaded into DuckWeb and the student is eligible for registration, the student can register for classes.

### Justification for a New System
In order to determine which classes to select for the next term a student must thoroughly review the respective departments Degree Overview which can be time consuming and overwhelming. If the student desires assistance, they can schedule a meeting with an academic advisor which, in some instances, can take more than two weeks (especially with changes to advising causing it to be moved to Tykeson Hall). Once class registration begins, it’s a race against the clock for students to get into the classes that they require. If student’s don’t know what classes to take, and their advisor appointment is scheduled several days after their registration time, then the odds of the classes they do need being full dramatically increases, potentially delaying a student’s graduation time. 

Additionally, many undeclared students have yet to decide on their major, making it more difficult to select which classes to take. It’s a very common problem for students to end up taking classes, which can cost up to $3000 each, only to find out later that they had no value for their degree. Students also frequently switch between majors based on interests and have very little way to know in advance which completed courses apply for credits within a new major. As a result, students are forced to spend more money on classes they don’t need, and ultimately have their graduation delayed. 


### Operational Features of the Proposed System
The system, r3gT0Ols (regtools), is being created with the intent of providing students at the University of Oregon with quick and reliable assistance during registration periods. 

* The system determines which requirements the student has not completed such as remaining core classes, upper division electives, or other required courses. 
* Undeclared students will have the ability to enter the majors that they are considering, the system will automatically analyze each majors requirements in search of overlaps. 
  * The system will then suggest the classes which will ultimately help progress the student towards graduation, regardless of the major they end up selecting later on. 
* The system also comes with functionality such as notifying the student when they are eligible for registration and when a previously full class now has an opening. 
* The system will attempt to project class schedules for future terms based on historical data on course availability to aid in the long term scheduling of classes.

### User Classes
The target user for r3gT0Ols is students at the University of Oregon, although it has the potential to be expanded to other majors as well as educational institutions. 
* r3gT0Ols is to be designed under the assumption that the students want the system to be fast, easy to use, and reliable so that there are no issues pertaining to the student's registration
  * The student has to be a current student at the UO with a minimum of 1 quarter left in the major
  * The student must be capable of obtaining a current copy of their degree audit in order for the software to accurately create a possible schedule for them.
* Developers and Administrators will have access to a _Test Mode_ where they can check for bugs and test out new features. This developer mode would be a configuration that system administrators and developers could use to change any aspect of the program.


### Modes of Operation
In this system, regTools, there are two main modes of operation: the _**student use mode**_ and _**test mode**_. 

* **Student use mode** will be the primary mode of operation, providing the student with relevant information pertaining to the suggested classes. In this mode the student will be able to import their degree audit to load/update their academic information saved by the system, generate suggested classes for a selected term, and opt in for notifications on selected classes. 

* **Test mode** will be used solely by Developers and Administrators for testing new features and bug checking during development.

###  Operational Scenarios (Also Known as “Use Cases”)

#### Case A: First launch

**Preconditions:** A student at the University of Oregon has logged in to DuckWeb and have downloaded their degree audit in HTML format. 

1. The user launches r3gT0Ols for the first time.
2. The system performs initial information scraping to build a database of courses.
3. The system prompts the user to import their degree audit file and the user does so.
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

#### Case C: Importing a new degree audit

**Preconditions:** The student has finished new courses since first importing their degree audit and has manually downloaded it in HTML format from Duckweb.

1. The user launches r3gT0Ols, clicks on the 'import degree audit' button, and chooses the file.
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

**Preconditions:** The student has imported an up-to-date degree audit to the system ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch)/[Case C](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-c-importing-a-new-degree-audit)).

1. The user launches r3gT0Ols and clicks on the 'degree roadmap' button.
2. The system initially displays a list of degree requirements that have been met and are yet to be met by the user.
3. The user clicks on the 'create roadmap' button, and the system asks the user to input conditions and constraints such as term to graduate by, maximum number of major courses per term, etc.
4. The system, using the conditions that were input and existing profile data, generates multiple potential roadmaps for the student containing courses that the student will need to take and which terms they should be able to take them. (Information on which courses are offered during which term will be predicted using past data and may not be accurate.)
5. The student may copy down a roadmap that looks ideal to them and/or add courses to their watchlist from the displayed roadmap.

**Postconditions:** The generated roadmaps are saved by the system until new roadmaps with updated data or different constraints are generated.

## Specific Requirements
Work in progress
### External Interfaces (Inputs and Outputs)
#### Inputs

* **Degree Audit Import**
  * **Description:** The user may import their degree audit to inform the system of the student's course history for use with degree requirements checking and long term planning functionality.
  * **Source of input:** The user shall download their degree audit from Duckweb and import it via a GUI interface of the system.
  * **Valid range of input:** The user shall not make any modifications to the formatting of the downloaded degree audit.
  * **Units of measure:** N/A
  * **Data formats:** HTML

* **Majors Shortlist**
  * **Description:** The user may select the major(s) they are considering.
  * **Source of input:** The user shall enter their majors through standard input or by selecting from a GUI drop down menu.
  * **Valid range of input:** The user shall enter no more than two majors at the same time without resetting existing inputs.
  * **Units of measure:** N/A
  * **Data formats:** Text format specified by design for standard input or manual GUI selection

#### Output

* Suggested Class List - When a student selects a term, a list of suggested classes will be provided for that specific term.
  * Student can choose to have the suggested classes written to a file 
* 



### Functions
Work in progress
### Usability Requirements
Work in progress

### Performance Requirements

(From the SRS provided by Anthony Hornof, 2020)

Upon startup, we want to have a GUI that appears that has buttons and text boxed that the student’s can click on. Instead of having to use a terminal window to type in commands, we want to map those commands to buttons. The system needs to be able to startup within 2 seconds after clicking the application icon, and display the essential buttons and labels upon startup. The system will always try to give the best output, even if the system can’t connect to the database network, it will have a local copy of the data stored that it can use for offline/connection related issues. If for some reason the tree display doesn’t show up, then the program will always write a “.txt” copy of the student’s path for the student to use as reference. It will do this regardless. At system startup, the program will scan and parse the UO classes database in order to get relevant information on classes (requisites, when the classes are offered, empty/full). If for whatever reason the connection can’t happen, the system will rely on a local backup of the information, that will be updated with a recent class database upon every successful connection to the UO classes database.

### Software System Attributes

Overall, this system must be very user friendly and reliable so that any student, regardless of their technical background, can use it easily and intuitively to check what classes to sign up for. The product must not only be easy to use for the students, but it also has to be easily maintainable by any administrative staff that might not have a strong background in programming as well. Because reliability is something that’s so important for ease of use, we don’t want to have a situation come up where a student runs into an error due to a scenario that we hadn’t thought of. This requires extensive troubleshooting on our end, and we plan on rigorously testing this through the following cases: The student is undeclared, the student doesn’t want to take summer quarters, and the desired classes are full for that particular quarter, and the system can update classes for all quarters. If for whatever reason a user does encounter an error with our system, we want to make it very clear as to why the error had occurred, and prompt them to redo and continue any requirement they might have forgotten to fill out. Our software is intended to continue to run regardless of any errors a user might encounter such as an invalid degree audit, or an invalid/ unrecognized major/ schedule conflict. Our files will display mappings and timelines of the future courses in app that can be exported as a text file for our users to reflect on when registering for classes. Security is a very important factor as well. We don’t want someone being able to access the database to release the student’s degree audit information (GPA, Name, Age, etc.). We plan on using a variety of encrypting techniques and secure storage techniques in order to ensure that the student’s information is safe, and that unauthorized personnel can’t change the class information with incorrect information. Because this information is always going to be updated by school administrators, we need it to be easily updatable. This is going to be implemented by having the administrative users being able to change the class information on the main website then having our software have monthly scans that scrape all of the class data for any changes and updates. If there is any change in the way the “UO classes” data is organized, it can easily be changed by an administrator to change how we parse the selected information. This should allow an easy to maintain system that students can reliably use to gain knowledge into what classes they still need to take.


##  References
Krüger, Nico. “How to Write a Software Requirements Specification (SRS Document).” Perforce Software, www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document.

Vasalli, Kevin. “Collaborative ENotebook Research Testbed Software Requirements Specification.” Team Green Apple, 2005, www.se.rit.edu/~greenapple/docs/example%20SRS.doc.
##  Acknowledgements
This document is built directly upon a template provided by Anthony Hornof, produced by him in 2019. That template itself was built slightly on another document produced by Stuart Faulk in 2017 as well as other publications.
