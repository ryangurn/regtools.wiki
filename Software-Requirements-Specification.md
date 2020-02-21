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


## The Concept of Operations

### Current System or Situation

It is currently time consuming and inconvenient for a student at the University of Oregon considering different sets of majors and minors to map out a plan for each combination. For each major and minor, the student must visit and navigate each department's (unique) website and verse oneself in the requirements of the major/minor they are seeking. Next, the student must determine which courses must or may be taken in which order, determine which requirements have already been fulfilled and which have not, determine the amount of credits they will have to take each term, etc. Academic advisors are available to students, but students must schedule and commit a block of time whenever they would like to consult one. On top of that, since academic advisors cannot be familiar with all of the requirements or sequences of courses for each major, advisors will often have to go through the exact same steps outlined above.

It should be acknowledged that _Degree Guide_, a tool that assesses a student's completion of major/minor and general degree requirements and their completion, is already available to students. However, _Degree Guide_ can only categorize and list course requirements. It cannot provide information on what classes are prerequisites for other classes, nor can it recommend a sequence or priority list of courses for the student to take based on a long-term plan. Also missing, is the ability to group overlapping requirements across majors and minors. This makes it difficult to assess the theoretical minimum and maximum credits and courseload needed for anything more than a single major.

In addition, it is currently difficult to access information on courses that the student may want to take in the future. If the student is already aware of which classes they would like to take and whether they are available, existing tools may be sufficient for the student's successful registration. To register for classes at the University of Oregon, students must do so through the University's website, _DuckWeb_. Students may also use _Schedule Builder_, which allows them to select classes and view their prospective class schedule in an easy and simple way. However, _Schedule Builder_ only shows course information on terms for which registration is open or about to open. _Schedule Builder_ does not attempt to provide any information outside the scope of immediately upcoming terms and does not attempt to provide assistance with overall planning of courses based on major or minor selection. Once the student sees a schedule that they like, they can send the selected schedule to _DuckWeb_. Once the schedule is loaded into _DuckWeb_ and the student is eligible for registration, the student can register for classes. The student must manually check for the date and times they become eligible for registration and also manually check whether a course has had a change in availability.

### Justification for a New System

As stated in the previous section, determining which majors and/or minors a student may take is difficult and time consuming and can be overwhelming. If the student desires assistance, they can schedule a meeting with an academic advisor which, in some instances, can take more than two weeks (especially with changes to advising causing it to be moved to Tykeson Hall). Even an advisor may need to take the same steps as a student would while attempting to find the needed information with the currently avaliable systems. Most of the time, this leads to guessing or errors. Additionally, many undeclared students have yet to decide on their major, making it more difficult to select which classes to take. Students also frequently add or switch between majors for various reasons and have little way to conveniently determine which completed courses apply for credits within a new major.

Once class registration begins, it is a race against the clock for students to get into the classes that they are required to take. The issue is that sometimes students don't know what classes they should take when their registration opens up, leading to a delay in their registration process. In some cases, they might be waiting for their advising appointment before making any decisions. While waiting, the classes they need could potentially fill up and the student may lose the chance to register for them. Some required classes are only offered during certain terms and missing out on them can delay a students graduation time. Students know that this is the case and it places a lot of pressure on them to register quickly. This pressure to register as soon as possible can lead students to make rash decisions. It is very common for students to end up taking classes, which can cost up to $3000 each, only to find out later that they did not count towards their degree. As a result, students are forced to spend money on classes they don’t need, and in certain situations, this may delay their gradutation time.

While existing systems necessarily need not be replaced in their entirety, it is imperative that students be provided with a software system that alleviates these problems. First, students must be able to have a unified and convenient way of browsing and navigating major/minor requirements. Second, students must be provided a way of easily approximating a potential long term course plan for any combination of majors and minors based on their current course history. Third, students must be provided assistance during periods of registration such that it is easy for a student to monitor their registration eligibility and the availability of certain courses. This will provide a less stressful registration experience and a more useful system that will boost the satisfaction and efficiency of the course selection process.

### Operational Features of the Proposed System
The proposed system, regTools, is being created with the intent of providing students at the University of Oregon with quick and reliable assistance during registration periods and with long term planning of major/minor requirements.

* The system determines which requirements the student has not completed such as remaining core classes, upper division electives, or other required courses. 

* Undeclared students will have the ability to enter the majors that they are considering, the system will automatically analyze each majors requirements in search of overlaps. The system will then suggest the classes which will ultimately help progress the student towards graduation, regardless of the major they end up selecting later on. 
  
* The system also comes with functionality such as notifying the student when they are eligible for registration and when a previously full class now has an opening. 

* The system will attempt to project class schedules for future terms based on historical data on course availability to aid in the long term scheduling of classes.

### User Classes
The target user for regTools is students at the University of Oregon, although it has the potential to be expanded to other educational institutions. 

The student must be currently enrolled at the UO with a minimum of 1 quarter left in the completion of their major(s).

The student must be capable of obtaining a current copy of their degree audit through _Degree Guide_ in order for the software to accurately create a possible schedule for them.


### Modes of Operation
In this system, the _**student use mode**_ is the primary mode of operation. 

* **Student use mode** provides the student with relevant information pertaining to the suggested classes they should take based on their current majors/minors combination. In this mode, the student will be able to load/update their academic information saved by the system, generate suggested classes for a selected term, and opt in for notifications on classes they are interested in. 

###  Operational Scenarios (Also Known as “Use Cases”)

#### Case A: First launch

**Brief description:** This use case describes the first-time launch and setup process of the system by a student.

**Actors:** A student.

**Preconditions:** A student at the University of Oregon has logged in to DuckWeb and reviews their degree audit, keeping in mind which classes they have taken. 

1. The user launches regTools for the first time.

2. The system performs initial information scraping to build a database of courses.

3. The system prompts the user to enter their major and the system saves this data. If the user is undeclared, they may input the various majors they are considering.
   
4. The system displays a list of classes relevant to the user's major(s), grouped by the class subject (e.g CIS, MATH, ENG, etc.)

5. The user goes through each subject and marks the classes which they have completed.

6. The system saves which classes the student has already taken.

7. The user is now ready to use all functionality of the system.

**Postconditions:** The user's data is saved by the system in a discrete location and readily available upon the next use.

#### Case B: Adding courses to the watchlist

**Brief description:** This use case describes a student adding courses to the program watchlist for the system to monitor.

**Actors:** A student.

**Preconditions:** The student has completed ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch)) 

1. The user launches regTools and is brought to the homescreen.

2. The user selects the option to view the classes they must take.

3. The system displays a list of courses for students required by the user's major(s).

4. The user selects courses from the displayed list to add them to the watchlist.

5. The user may also manually type in a course code (e.g. CIS-422) or CRN (e.g. 21815) to add it.

6. Once the class has been added, the system saves the data so that it may be accessed in the future.

7. The user may exit from the system or return to the main menu.

**Postconditions:** The system is now constantly monitoring courses on the watchlist for changes in availability.

#### Case C: Importing new degree information

**Brief description:** This use case describes a student updating their course history data in the system database so that they may be able to generate an up-to-date degree roadmap.

**Actors:** A student.

**Preconditions:** The student has finished new courses since first completing [Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch). 

1. The user launches regTools and is brought to the homescreen.

2. The user selects the option to update their degree information.

3. The system displays a list of classes relevant to the user's major(s), grouped by the class subject (e.g CIS, MATH, ENG, etc.).

4. The user goes through each subject and marks the classes which they have completed.

5. The system appends this new data to the same data created in [Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch). 

6. The user is now ready to use all functionality of the system with updated information. 

**Postconditions:** The student's data is updated and ready for future use with all system functions.

#### Case D: Class availability notifications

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

**Brief description:** This use case describes a student using the system to generate and browse potential degree roadmaps for a combination of majors or minors that they have already entered into the program.

**Actors:** A student.

**Preconditions:** The student has maintained an up-to-date course history for the system ([Case A](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-a-first-launch)/[Case C](https://github.com/ryangurn/regtools/wiki/Software-Requirements-Specification#case-c-importing-a-new-transcript))).

1. The user launches regTools and selects the 'degree roadmap' option.

2. The system initially displays a list of degree requirements that have been met and are yet to be met by the user.

3. The user selects the 'create roadmap' option and the system asks the user to input conditions and constraints such as term to graduate by, maximum and minimum number of major courses per term, and maximum and minimum credits per term.

4. The system generates multiple potential roadmaps for the student containing courses that the student will need to take and which terms they should be able to take them. 
   
   (Information on which courses are offered during which term will be predicted using past data and may not be accurate.)

5. The student may copy down a roadmap that looks ideal to them and/or add courses to their watchlist from the displayed roadmap.

**Postconditions:** The generated roadmaps are saved by the system until new roadmaps with updated data or different constraints are generated.

## Specific Requirements
### External Interfaces (Inputs and Outputs)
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

### Functions

1. **Generate Graduation Path** - This function will take a given major from user input and check if it is a valid major at the University of Oregon. If it isn’t, the system will prompt the user to re-enter a valid major. This function will then check the UO web degree requirements of the major(s) and will generate a class hierarchy to determine importance of each class. Once generated for each major/minor, the function will link common classes that share the same importance, and group them based on prerequisite information and quarters offered. The function then displays a visual representation of the classes (color coded) needed each quarter in order to graduate. The student has the option to interact with each class generated in the path, as well as the option to save the current state of their path to load later on.

* _Response to abnormal situations_: If for some reason a prerequisite class isn’t offered in the class database, or a database isn’t updated, the system will use the last instance of a successfully generated database that will be stored locally with every secure connection. 


2. **Save Path** - Saves the class hierarchy list that was generated from the _Generate Graduation Path_ function with any class complete/incomplete states that the user added/removed. This function is stored in a database for whenever a path wants to be loaded again.

   _Response to abnormal situations_: There might be a corrupt save, which would in return export the printable ".txt" file for the user instead to use for loading whenever they want to view their graduation path again. 


3. **Load Path** - Loads the class hierarchy list that was saved upon previous use of the system in the database. This function prompts the user to select the previous list from all entries in the saved database, and then returns the list in the same format for the computer to read again to generate the visual path for the user. This will keep in mind the classes the user had previously declared as "finished" as well as unlocks new classes that the user is eligible to take. Resumes the current state that the system was in upon previous use.

   _Response to abnormal situations_: In the event that the system is unable to load from the program itself, the user can import the generated ".txt" file for the system to parse.


4. **Export Plan** - The function takes the current state of the system (Assuming the graduation path has been generated), and initially checks to make sure that a path has been generated. The button will be unaccessible until a graduation path has been generated. The software will take the list of classes that were used to create the on screen visual output (generated by the generate graduation path function), and write it to an easy to read “.txt” file for the student to be able to reference. The system will do this to via the use of python’s standard file I/O functions from the python standard library.

   _Response to abnormal situations_: If for whatever reason there’s an error writing the file, then the system will display an on screen version of what would have been printed, and will give instructions on how to copy and paste the data into a savable document. We don’t expect that to ever be the case, but it’s a nice feature to have if that ever ends up happening. 


### Usability Requirements 

All functionality of the program must be completely usable through a GUI from startup. At no point should an intended user that is not a developer need to access a terminal or console interface to use the system.

The system must produce text based outputs of its generated information in tandem with its graphical representations.

At any point the student may abort the application without corrupting the application’s existing data such that it cannot be restored upon re-initialization. 

The system will periodically scrape data from the course requirements page, as well as UO class data that’s publicly available. This information is stored to a local backup upon every data scrape in the event that there is no connection.

After generating a set of roadmaps, the student will have the option to generate a new set of roadmaps using a different combination of majors and minors and different constraints, all without restarting the system.

The system will allow the student to directly interact with their visually displayed roadmaps. For example, students may be able to click on the classes on their path to add those courses to their watchlist. 

### Performance Requirements

The system must startup within approximately 3 seconds of clicking the application icon and display the essential elements of the GUI such as buttons and labels upon startup.

The system must always attempt to achieve its primary functions using the most recent data it can gather. Even if the system fails to gather data automatically or the user does not keep their information up-to-date, the system shall still make use of (potentially outdated) locally stored data whenever possible to provide its functionality.

The student must be able to get a generated class schedule path visually drawn out within 5 seconds, and written to a text file within 3 seconds.

The system shall automatically attempt to gather the most recent course information at startup and require no manual user input for maintaining an up-to-date database other than the student's course history.

### Software System Attributes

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


##  References
Krüger, Nico. “How to Write a Software Requirements Specification (SRS Document).” Perforce Software, www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document.

Vasalli, Kevin. “Collaborative ENotebook Research Testbed Software Requirements Specification.” Team Green Apple, 2005, www.se.rit.edu/~greenapple/docs/example%20SRS.doc.

##  Acknowledgements
This document is built directly upon a template provided by Anthony Hornof, produced by him in 2019. That template itself was built slightly on another document produced by Stuart Faulk in 2017 as well as other publications.
