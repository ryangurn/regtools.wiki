# Software Requirements Specification
|Authors|Key|
|---|---|
|Ryan Gurnick|rg|
|Joseph Goh|jg|
|Samuel Lundquist|sl|
|Mason Sayyadi|ms|
|Owen McEvoy|om|

## 1. SRS Revision History
|Date|Author|Description|
|---|---|---|
| 02/13/2020 | om | created initial document |
| 02/13/2020 | om/jg |created first version of the Concept of Operations |
| 02/13/2020 | jg |added more operational scenarios |
| 02/14/2020 | rg | moving changes over from gd |
| 02/15/2020 | om | modified Concept of Operations, began working on Specific Requirements |
| 02/18/2020 | jg | elaborated on input requirements according to SRS template |
| 02/19/2020 | ms | editing SRS document for language and consistency |
| 02/19/2020 | rg | adding to conOps, and changing 'transcript' to 'degree audit' |
| 02/19/2020 | om | updated conOps and external interfaces |
| 02/20/2020 | jg | updated ConOps with discussion of major/minor planning and _Degree Guide_'s limitations |
| 02/20/2020 | rg | Proof-reading... |
| 02/20/2020 | jg | Revamped performance requirements section and made general formatting improvements |
| 02/20/2020 | jg | Added brief descriptions and actors to use cases |
| 02/20/2020 | jg | Re-categorized/Re-wrote performance and usability requirements as appropriate |
| 02/20/2020 | sl | Grammar check and clarity revision |
| 02/27/2020 | om | Modified ConOps and began creating new use cases |
| 02/28/2020 | jg | Unified spelling of the word 'adviser' |
| 02/28/2020 | jg | Updated Cases C and E and marked B and D as 'to be deprecated' |


## 2. The Concept of Operations

### 2.1 Current System or Situation

It is currently time consuming and difficult for advisers at the University of Oregon to provide solutions to students who are seeking assistance with their registration. advisers can see up to ten students a day, each with their own unique interests and needs. For each student, an adviser must diligently read through that student's transcript as well as that student's major requirements, if they have declared a major. To successfully evaluate the students current situation, the adviser must then determine which of the requirements the student has or hasn't satisfied. If the student seeking assistance is undeclared, the adviser must suggest courses that overlap between the various majors the student is considering. 
It should be acknowledged that the _Degree Guide_, a tool that assesses a student's completion of major/minor and general degree requirements and their completion, is already available to both advisers and students. However, _Degree Guide_ can only categorize and list course requirements. It cannot provide information on what classes are prerequisites for other classes, nor can it recommend a sequence or priority list of courses for the student to take based on a long-term plan. Also missing, is the ability to group overlapping requirements across majors and minors. This makes it difficult to assess the theoretical minimum and maximum credits and course load needed for anything more than a single major.

In addition, it is currently difficult to access information on courses that the student may want to take in the future due to the fact that the university only publishes courses one term in advance. If the student is already aware of which classes they would like to take or is seeking a two year plan, advisers can inspect the university's class website of years past in order to make predictions on the future schedule. This requires a lot of tedious work for the adviser, taking up a lot of the limited time that could be better used for actually advising the student. Due to this, some advisers opt to give students a suggested schedule by simply suggesting classes that seem to follow a sequence or fulfill a requirement. This process can result in an inefficient solution in the event a class is not offered in the suggested term, potentially delaying the students progress towards graduation and thus costing them thousands of dollars. 

### 2.2 Justification for a New System

As stated in the previous section, advisers at the University of Oregon help students determine which classes they need to take in order to progress towards graduation. During class registration periods, advisers can only see about ten students per day resulting with students having to wait up to two weeks to for an appointment. Therefore the majority of students are unable to successfully schedule an advising appointment at an appropriate time and are forced to register for classes unadvised. This can lead to a student registering for classes which they do not have to take, which may not only delay their graduation but also cost them thousands of dollars. 

Part of the reason each advising session takes so long, is the repetetive and tedious work advisers do such as checking the student's degree guide, checking the student's major(s) requirements, looking for overlapping requirements if the student is undeclared, and trying to predict the availability of classes. RegTools will _automate_ these steps, decreasing the amount of time for each advising session. As a result, advisers will be able to meet with more students in a given day, thus significantly decreasing the wait time students experience when scheduling an advising appointment while also decreasing the number of students who end up registering for classes which they do not need to take. 

### 2.3 Operational Features of the Proposed System
The proposed system, regTools, is being created with the intent of providing advisers at the University of Oregon with quick and reliable assistance during registration periods and with long term planning of major/minor requirements.

* The system allows advisers to easily enter a students academic information 
* Undeclared students will have the ability to enter the majors that they are considering, the system will automatically analyze each majors requirements in search of overlaps. 
  * The system will then suggest the classes which will ultimately help progress the student towards graduation, regardless of the major they end up selecting later on. 
* The system will attempt to project class schedules for future terms based on historical data on course availability to aid in the long term scheduling of classes.

### 2.4 User Classes
The target user for regTools is advisers at the University of Oregon, although it has the potential to be expanded to other educational institutions. 

The student must be currently enrolled at the UO with a minimum of 1 quarter left in the completion of their major(s).

### 2.5 Modes of Operation
In this system, the _**adviser use mode**_ is the primary mode of operation. 

* **adviser use mode** provides the adviser with relevant information pertaining to the suggested classes they should present to the student based on the students current majors/minors combination. In this mode, the adviser will be able to input the students academic information which will be saved by the system and generate a long term plan for the student using the predicted scheduling of classes. 

### 2.6 Operational Scenarios (Also Known as “Use Cases”)

#### Case A: First Meeting

![Figure 2.6.1 Dynamic diagram of Case A](img/CaseA.png)

**Figure 2.6.1** Dynamic flowchart diagram of Case A

**Brief description:** This use case describes the first-time an adviser is meeting with a student.

**Actors:** An adviser.

**Preconditions:** An adviser at the University of Oregon has a scheduled meeting with a student for the very first time. Before the student arrives, the adviser logs in to DuckWeb and opens the student's Degree Audit. 

1. The adviser launches regTools and is brought to the main menu.
2. The system performs initial information scraping to build a database of courses.
3. The adviser clicks the class management option.
4. The adviser is then prompted to enter the students name and DuckID
5. The system recognizes that the student is not in the database
6. The system prompts the adviser to fill out the rest of the student's information
7. The adviser hits submit and the student is added as a new entry to the database
8. The system then displays a list of classes relevant to the student's major(s), grouped by the class subject (e.g CIS, MATH, ENG)
9. The adviser goes through the students Degree Audit and checks off each class the student has completed
   1. The system saves which classes the student has already taken.
10. The adviser may return to the main menu or exit the program

**Postconditions:** The student's data is successfully saved by the system in and readily available upon the next use.

#### Case C: Updating a student's academic information

**Brief description:** This use case describes an adviser updating a student's course history data in the system database so that they may be able to generate an up-to-date degree roadmap.

**Actors:** An adviser.

**Preconditions:** The student being advised has finished new courses since first completing [Case A](#case-a-first-meeting) or last completing the actions in this scenario.

1. The user launches regTools and is brought to the homescreen.

2. The user selects the class management option and chooses the student's profile by entering their name or ID number.

3. The system displays a list of classes relevant to the user's major(s), grouped by the class subject (e.g CIS, MATH, ENG, etc.).

4. The user goes through each subject and marks the classes which the student has newly completed.

5. The system appends this new data to the student profile created in [Case A](#case-a-first-meeting). 

6. The user is now ready to use all functionality of the system with updated information. 

**Postconditions:** The student's data is updated and ready for future use with all system functions.

#### Case D: Class availability notifications **< _to be deprecated_**

**Brief description:** This use case describes a student launching the system to monitor their watchlist and be notified of any changes.

**Actors:** A student.

**Preconditions:** The student has added courses to the waitlist for monitoring.

1. The user launches regTools and leaves it open.
   * _[optional requirement]_ The user may also enable an option to have regTools always be running in the background.

2. regTools periodically checks classes.uoregon.edu, updating its course database with the latest availability information.

3. When a class that is on the watchlist meets the following conditions, the system will alert the user with a notification on their device/via email.
   
   * A course has become full and no longer has any seats open for registration
   * The number of open seats in a course has fallen to a specified threshold
   * A course has become available again when it was previously full (due to added seats or students dropping)

4. The student may open Duckweb to act on the alert (or know that one of their options have been eliminated).

**Postconditions:** regTools continuously monitors for changes in availability of courses in the watchlist unless the system is aborted or courses are removed from the watchlist.

#### Case E: Viewing major/degree progress and potential roadmaps

**Brief description:** This use case describes an adviser using the system to generate and browse potential degree roadmaps for a combination of majors or minors that are a part of the student's saved profile.

**Actors:** An adviser.

**Preconditions:** The student has an up-to-date course history in their profile ([Case A](#case-a-first-meeting)/[Case C](#case-c-updating-a-students-academic-information)).

1. The user launches regTools and selects the 'degree roadmap' option.

2. The system initially displays a list of degree requirements that have been met and are yet to be met by the user.

3. The user selects the 'create roadmap' option and the system asks the user to input conditions and constraints such as term to graduate by, maximum and minimum number of major courses per term, maximum and minimum credits per term. The user may also choose a different combination of majors and minors from what is stored in the student's profile.

4. The system generates multiple potential roadmaps for the student containing courses that the student will need to take and which terms they should be able to take them. 
   
   (Information on which courses are offered during which term will be predicted using past data and may not be accurate.)

5. The user may show the generated roadmaps to the student being advised so that the student being advised may copy down an ideal roadmap or the user may export a roadmap in a file and send it to the student.

**Postconditions:** The generated roadmaps are saved by the system until new roadmaps with updated data or different constraints are generated.

## 3. Specific Requirements
### 3.1 External Interfaces (Inputs and Outputs)
#### Inputs

**Classes Offered**
* **Description:** This is a website that has all the data pertaining to the class schedule of a term that the system will be scraping data from
* **Source of input:**  https://classes.uoregon.edu
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Valid Range of Input:** Once the parsing module has been implemented, the website may not undergo HTML structural changes
* **Units of Measure:** N/A
* **Import Data Format:** HTML
* **Export Data Format:** .json file

**Major Requirements**
* **Description:** This is a website that has all the data pertaining to the requirements of a specific major
* **Source of input:**  http://catalog.uoregon.edu/majors/
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Valid Range of Input:** Once the parsing module has been implemented, the website may not undergo HTML structural changes
* **Units of Measure:** N/A
* **Import Data Format:** HTML
* **Export Data Format:** .json file

**General Requirements** 
* **Description:** This is the website that has the general requirements a student must have in order to be eligible for graduation
* **Source of input:** https://registrar.uoregon.edu/current-students/bachelors-degree
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Valid Range of Input:** Once the parsing module has been implemented, the website may not undergo HTML structural changes
* **Units of Measure:** N/A
* **Import Data Format:** HTML
* **Export Data Format:** .json file

#### Outputs

**Student Major Shortlist**  
* **Description:** This is the file that stores the major(s), as entered by the student in ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch))
* **Source of input:**  User input
* **Valid Range of Input:** The major must be recognized as an official major by the system
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Units of Measure:** N/A
* **Data Format:** .txt file

**Completed Class List**
* **Description:** This is the file that stores the classes, as entered by the student in ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch)/[Case C](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-c-importing-a-new-transcript))
* **Source of input:**  User input
* **Valid Range of Input:** The classes must be recognized as an official class by the system
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Units of Measure:** N/A
* **Data Format:** .txt file

**Roadmaps**
* **Description:** This is the file that stores the user's selected roadmaps so that they may be viewed at a later time
* **Source of input:**  User input
* **Valid Range of Input:** N/A
* **Destination of Output:** A discrete location in the user's Documents directory 
* **Units of Measure:** N/A
* **Data Format:** .txt file

### 3.2 Functions

1. **Generate Graduation Path** - This function will take a given major from user input and check if it is a valid major at the University of Oregon. If it isn’t, the system will prompt the user to re-enter a valid major. This function will then check the UO web degree requirements of the major(s) and will generate a class hierarchy to determine importance of each class. Once generated for each major/minor, the function will link common classes that share the same importance, and group them based on prerequisite information and quarters offered. The function then displays a visual representation of the classes (color coded) needed each quarter in order to graduate. The student has the option to interact with each class generated in the path, as well as the option to save the current state of their path to load later on.

* _Response to abnormal situations_: If for some reason a prerequisite class isn’t offered in the class database, or a database isn’t updated, the system will use the last instance of a successfully generated database that will be stored locally with every secure connection. 


2. **Save Path** - Saves the class hierarchy list that was generated from the _Generate Graduation Path_ function with any class complete/incomplete states that the user added/removed. This function is stored in a database for whenever a path wants to be loaded again.

   _Response to abnormal situations_: There might be a corrupt save, which would in return export the printable ".txt" file for the user instead to use for loading whenever they want to view their graduation path again. 


3. **Load Path** - Loads the class hierarchy list that was saved upon previous use of the system in the database. This function prompts the user to select the previous list from all entries in the saved database, and then returns the list in the same format for the computer to read again to generate the visual path for the user. This will keep in mind the classes the user had previously declared as "finished" as well as unlocks new classes that the user is eligible to take. Resumes the current state that the system was in upon previous use.

   _Response to abnormal situations_: In the event that the system is unable to load from the program itself, the user can import the generated ".txt" file for the system to parse.


4. **Export Plan** - The function takes the current state of the system (Assuming the graduation path has been generated), and initially checks to make sure that a path has been generated. The button will be unaccessible until a graduation path has been generated. The software will take the list of classes that were used to create the on screen visual output (generated by the generate graduation path function), and write it to an easy to read “.txt” file for the student to be able to reference. The system will do this to via the use of python’s standard file I/O functions from the python standard library.

   _Response to abnormal situations_: If for whatever reason there’s an error writing the file, then the system will display an on screen version of what would have been printed, and will give instructions on how to copy and paste the data into a savable document. We don’t expect that to ever be the case, but it’s a nice feature to have if that ever ends up happening. 


### 3.3 Usability Requirements 

All functionality of the program must be completely usable through a GUI from startup. At no point should an intended user that is not a developer need to access a terminal or console interface to use the system.

The system must produce text based outputs of its generated information in tandem with its graphical representations.

At any point the student may abort the application without corrupting the application’s existing data such that it cannot be restored upon re-initialization. 

The system will periodically scrape data from the course requirements page, as well as UO class data that’s publicly available. This information is stored to a local backup upon every data scrape in the event that there is no connection.

After generating a set of roadmaps, the student will have the option to generate a new set of roadmaps using a different combination of majors and minors and different constraints, all without restarting the system.

The system will allow the student to directly interact with their visually displayed roadmaps. For example, students may be able to click on the classes on their path to add those courses to their watchlist. 

### 3.4 Performance Requirements

The system must startup within approximately 3 seconds of clicking the application icon and display the essential elements of the GUI such as buttons and labels upon startup.

The system must always attempt to achieve its primary functions using the most recent data it can gather. Even if the system fails to gather data automatically or the user does not keep their information up-to-date, the system shall still make use of (potentially outdated) locally stored data whenever possible to provide its functionality.

The student must be able to get a generated class schedule path visually drawn out within 5 seconds, and written to a text file within 3 seconds.

The system shall automatically attempt to gather the most recent course information at startup and require no manual user input for maintaining an up-to-date database other than the student's course history.

### 3.5 Software System Attributes

Overall, this system must be very user friendly and reliable so that any student, regardless of their technical background, can use it easily and intuitively to check what classes to sign up for. 

* The product must not only be easy to use for the students, but it also has to be easily maintainable by any administrative staff that might not have a strong background in programming as well. 

* We don’t want to have a situation come up where a student runs into an error due to a scenario that we hadn’t thought of. 


This requires extensive troubleshooting on our end, and we plan on rigorously testing this through the following cases: 

* The student is undeclared
The student doesn’t want to take summer quarters, and the desired classes are full for that particular quarter, and the system can update classes for all quarters. 
If for whatever reason a user does encounter an error with our system, we want to make it very clear as to why the error had occurred, and prompt them to redo and continue any requirement they might have forgotten to fill out. 

Our software is intended to continue to run regardless of any errors a user might encounter such as an invalid degree audit, or an invalid/ unrecognized major/ schedule conflict. Our files will display mappings and timelines of the future courses in app that can be exported as a text file for our users to reflect on when registering for classes. 

Security is a very important factor as well. We don’t want someone being able to access the database to release the student’s degree audit information (GPA, Name, Age, etc.). 

* We plan on using a variety of encrypting techniques and secure storage techniques in order to ensure that the student’s information is safe, and that unauthorized personnel can’t change the class information with incorrect information. 

Because this information is always going to be updated by school administrators, we need it to be easily updatable. This is going to be implemented by having the administrative users being able to change the class information on the main website then having our software have monthly scans that scrape all of the class data for any changes and updates. If there is any change in the way the “UO classes” data is organized, it can easily be changed by an administrator to change how we parse the selected information. This should allow an easy to maintain system that students can reliably use to gain knowledge into what classes they still need to take.


##  4. References
Krüger, Nico. “How to Write a Software Requirements Specification (SRS Document).” Perforce Software, www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document.

Vasalli, Kevin. “Collaborative ENotebook Research Testbed Software Requirements Specification.” Team Green Apple, 2005, www.se.rit.edu/~greenapple/docs/example%20SRS.doc.

##  5. Acknowledgements
This document is built directly upon a template provided by Anthony Hornof, produced by him in 2019. That template itself was built slightly on another document produced by Stuart Faulk in 2017 as well as other publications.
