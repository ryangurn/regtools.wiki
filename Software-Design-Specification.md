# Software Design Specification

**_TODO_:**

* Remove modules that we aren't doing (everything besides data store, web scraper, and UI modules) and go a bit more in-depth on the ones that remain.
* Update use case to reflect design decisions and highlight behind-the-scenes technical aspects
* Add diagrams (both static and dynamic) as appropriate

|Authors|Key|
|---|---|
|Ryan Gurnick|rg|
|Joseph Goh|jg|
|Samuel Lundquist|sl|
|Mason Sayyadi|ms|
|Owen McEvoy|om|

## Table of Contents



## 1. SDS Revision History

| Date    | Author | Description          |
| ------- | ------ | -------------------- |
| 02/13/2020 | sl | Initial SDS Template |
| 02/13/2020 | sl | SDS Rough Draft |
| 02/14/2020 | jg | Updated formatting, Migrated software module descriptions to the appropriate section, added basic acknowledgements, added brief rough draft of software architecture section |
| 02/14/2020 | rg | moving changes over from gd |
| 02/18/2020 | jg | Added to overall design rationale section |
| 02/19/2020 | rg | Adding to operational scenarios |
| 02/20/2020 | om | Adding design rationale to software modules |
| 02/20/2020 | ms | Adding operation use cases |
| 02/20/2020 | sl | Updated software architecture section |
| 02/27/2020 | jg | Updating document based on new focus for advisers as users and related feature/design choices |
| 02/28/2020 | jg | Unified spelling of the word 'adviser' across documents |
| 02/28/2020 | jg | Updated software architecture and use case A diagrams |
| 03/05/2020 | jg | Updated software module and use case listings as well as updating and replacing all use case diagrams |
| 03/07/2020 | jg | All mentions of regTools changed to _Registration Tools_ |
| 03/07/2020 | jg | Added static UML class models for Class and Status Data Store and Class Web Scraper modules |


## 2. System Overview

This project is designed to be a class registration and planning assistant primarily for use by University of Oregon advisers. It provides useful information to the adviser and students being advised about which classes are available, how often they are offered, and which classes the student should take in order to make progress towards graduation. advisers will also be able to easily structure multiple course road maps for students' college careers based on their current status within a major (or set of majors). The program will provide this information by scraping data from classes.uoregon.edu and from the students degree audit or unofficial transcript on Duckweb should they choose to provide it.


## 3. Software Architecture

### 3.1 Components and Functionality

![Figure 3.1.1 Software Architecture Diagram](img/SoftwareArchitecture.png)

**Figure 3.1.1** Software Architecture Diagram

Below is the set of components as well as a brief description of their function:

_**Information Accumulation Modules**_
* **Class Web Scraper:** Accesses [classes.uoregon.edu](http://classes.uoregon.edu) to collect information regarding classes offered and the related metadata for the class offering.
  
  * **Interaction:** This module is activated by the Data Processing Scheduler. Once activated it retrieves class information from the uoregon website. Upon retrieval, this module will send updated class information to the Class and Status Data Store module.

* **Major Requirements Scraper:** Accesses [catalog.uoregon.edu](http://catalog.uoregon.edu/majors/) and the related pages to compile metadata for majors, minors, and specialization paths within each department at the University of Oregon. This module will also aid in the collection of the roadmaps for determining a graduation path.
  
  * **Interaction:** This module is activated by the Data Processing Scheduler. Once activated it retrieves major requirements information from the uoregon website. Upon retrieval, this module will send updated class information to the **Class and Status Data Store** module.

* **Data Processing Scheduler:** This module will handle the triggering and scheduling of the **Class Web Scraper** module and the **Major Requirements Scraper** module. It will ensure that the data is not being queried to often.
  
  * **Interaction:** The **Data Processing Scheduler** is used to trigger the **Class Web Scraper** and **Major Requirements Scraper** to retrieve all necessary information for the program. This newly collected information is then passed to the **Class and Status Data Store**.

**Class and Status Data Store:** This module is a database of courses and their statuses, as well as the user’s course history.

* **Interaction:** This module consistently receives fresh data from the Class Web Scraper and Major Requirements Scraper. This allows it to provide (and in turn receive) up-to-date data from the **Adviser Interaction Center** modules.

_**Adviser Interaction Center (UI):**_

* **Class Management:** Graphical user interface for managing student profiles, listing courses, and updating course history
  
  * **Interaction:** This module will interact with the **Class and Status Data Store**, mainly to receive student and class information and update the student's course history.  

* **Long Term Planning:** Assesses and displays major and degree requirements to fulfill and also creates and shows long term roadmaps accordingly
  
  * **Interaction:** This module will interact with the **Class and Status Data Store** for degree requirements, information about classes provided at the University of Oregon, and the student's current course history.


### 3.2 Design Rationale

_Maintainability_, more specifically _changeability_, is one advantage of defining a clear flow of data from the **Information Accumulation** components, to the **Data Store**, and finally to the **User Interaction** modules. For example, if a change to the way the system collects information from _classes.uoregon.edu_ is required, that change can be made independently of other software components. Similarly, changes in the **User Interaction Center** module do not require significant changes to already existing functions of the **Class and Status Data Store** or **Information Accumulation** modules.

Additionally, the system has a degree of _reliability_ and _fault tolerance_. Though the **User Interaction Center** module require information from the **Data Store** and the **Data Store** is dependent on data from the **Information Accumulation** module, if an issue in one of the modules cause a failure to provide up-to-date information, other modules can still operate using existing data, and recovering the system would only involve recovery of the component that failed.


## 4. Software Modules

**TODO: Add diagrams and specific design descriptions to each module**

### 4.1 Information Accumulation Modules

#### 4.1.1 Class Web Scraper

![Figure 4.1.1 Static UML class diagram for Class Web Scraper](img/ClassDiagram-ClassWebScraper.png)

**Figure 4.1.1** Static UML class diagram for Class Web Scraper

**Purpose:** The purpose of this module is to allow the system to capture class information from classes.uoregon.edu and ensure that its properly parsed. This information includes data such as lecture/lab times, the lecturer, the cost of the course, and a course summary.

**Interactions:** This module will interact directly with the class and status data store to save the information either to disk or to a location. The class web scraper will also be triggered by the data processing schedule at runtime.

**Rationale:** A module designated for scraping class information is essential because this information is required by the system to accurately provide a student or adviser with scheduling solutions. Furthermore since the HTML structure of this website is unique, the parser used to scrape the majors requirements would not be applicable. This makes modifying the module easier in the event that the format of [classes.uoregon.edu](http://classes.uoregon.edu) ever changes, without effecting the other modules.


#### 4.1.2 Majors Requirements Scraper

**Purpose:** The purpose of this module is to allow the system to collect information about each majors requirements from catalog.uoregon.edu/majors.

**Interactions:** The module will interact directly with the class and status data store to save the information either to disk or to a location. The Majors Requirements Scraper will also be triggered by the data processing schedule at runtime. 

**Rationale:** This module is designated for scraping data pertaining to each majors requirements at the University of Oregon. This information will enable the system to determine which classes it should suggest to the student being advised based on their major(s). Furthermore since the HTML structure of this website is unique, the parser used to scrape the class information would not be applicable. This makes modifying the module easier in the event that the format of [catalog.uoregon.edu](http://catalog.uoregon.edu/majors/) ever changes.


#### 4.1.3 Data Processing Scheduler

**Purpose:** The purpose of this module is to trigger other modules within the information and accumulation component to perform data retrieval which will be used to update the class & status data store. This allows updates to any data to be done in a clean and concise manner. It operates as a clock to ensure that the correct data is collected at the proper time and stored to the correct location.

**Interactions:** The data processing scheduler has functions that trigger the execution of the Majors Requirements Scraper and the Class Web Scraper modules. The newly collected data is then passed onto the Class & Status Data Store module.

**Rationale:** The Data Processing Scheduler module ensures that the data maintained by the **Class & Status Data Store** is up to date with the latest information. It performs completely independent from the rest of the modules in the Information Accumulation Modules, so changes to the scheduling will not effect the other modules. 


### 4.2 Class and Status Data Store

![Figure 4.2.1 Static UML class diagram for Class and Status Data Store](img/ClassDiagram-DataStore.png)

**Figure 4.2.1** Static UML class diagram for Class and Status Data Store

**Purpose:** The purpose of the **Class and Status Data Store** is to store the relevant data pertaining to the classes the student being advised must take or desires to take. In addition to the class itself, this module stores the number of remaining spaces in the class, the time & date of the class, and the instructor of the class. 

**Interactions:** This module consistently receives fresh data from **Information Accumulation Modules**. This allows it to provide the data to the background notification system, in the event a previously full class now has an available spot. Furthermore, it provides the data used by the **User Interaction Center** modules. 

**Rationale:** The data collected from the **Information Accumulation Modules** will be converted to JSON format and stored in a SQLite database. This enables the system to ensure that the data being stored is in a uniform format that other modules rely on.  Additionally, the data is stored in a secure location to be reliably accessed by the other modules.


### 4.3 User Interaction Center (UI)

#### 4.3.1  Class Management

**Purpose:** The class management module is designed to present the user with class information in a simple and insightful way. The user will be able to select which classes they have already taken and flag classes they are interested in taking. The system will indicate which classes will help progress the user towards graduating. For each class, the information that will be displayed is: 

* The number of remaining spots
* The time, days, and location
* The lecturer
* The course summary

**Interactions:** This module will interact with the class and status data store, mainly to gather class information and allow monitoring of a student's courses of interest. 

**Rationale:**  The Class Management module enables the system to collect user information via user input. It displays classes, grouped by their subject, in an organized manner. This system saves the data of completed classes and flagged classes to a discrete location in the user's system so that it may be accessed on a later use. The result of this design is that the Class Management module may undergo maintenance without effecting the performance of the Long Term Planning module.


#### 4.3.2 Long Term Planning

**Purpose:** The long term planning module is designed to provide an effective interface to the user for planning out their long term goals throughout their college career. The user will be able to input their major(s) to limit the scope of the system's schedules. It will provide information to the student being advised about what terms to take certain classes and how to evenly spread out their classes over four years of education.

**Interactions:** This module will interact with the class and status data store for information about classes provided at the University of Oregon, as well as the student’s degree audit on Duckweb.

**Rationale:** This module provides the system with the functionality of long term planning. Since the University of Oregon  only releases the schedule for one term in advance, this module will predict the schedule of classes by analyzing which terms classes are historically offered in. This will allow the system to provide the user predicted schedules so that they may easily visualize their progress towards graduation.


## 5. Operational Scenarios (Use Cases)

**TODO: Update all use case descriptions to match that of SRS.**

**TODO: Change use case content to provide insight into software design**


#### **Case A First Meeting**

![Dynamic flowchart diagram of Case A grouped by modules](img/CaseA-Modules.png)

**Figure 5.1** Dynamic flowchart diagram of Case A grouped by modules

**Actor:** *Student*

**Brief Description:** A University of Oregon adviser or student has downloaded the _Registration Tools_ application to their computer and launches it for the first time. 

**Preconditions:** A University of Oregon student has logged into DuckWeb and has reviewed their degree guide (Student Menu > Degree Guide - Interactive > "Degree Guide" > Duck ID Login Page > Request Audit > Run Degree Audit > View Audit).

1. The student will launch _Registration Tools_ for the first time and be greeted by a welcome display. 
2. The user will be asked the first time to perform the initial information processing and scraping from classes.uoregon.edu to collect a database.
   1. If a database is already present with the installation then the user will be able to optionally choose the prior one. (This is to prevent the need for an internet connection to run the application)
3. The system will then ask for the student to input some information regarding their degree audit, this will aid in providing accurate information based on the students goals and completed course load.
4. _Registration Tools_ then processes all of this information, and then saves the students degree information as well as major/degree progress based on the selected course roadmap.
5. The student will be able to continue utilizing the functionality of the application moving forward. 

**Postconditions:** The student's data has been entered and processed by the application and the student has had the opportunity to re-generate the classes data (from classes.uoregon.edu) or use a predefined database. The student will be able to access the entire application after this case has completed.


#### **Case B**: Importing new degree information.

![Dynamic flowchart diagram of Case B grouped by modules](img/CaseB-Modules.png)

**Figure 5.2** Dynamic flowchart diagram of Case B grouped by modules

**Actor:** *Student*

**Brief Description:** This use case is intended for when the student has completed new courses to update the system, or inputting degree data the first time the system launches as well.

**Preconditions**: The student has finished new courses since first completing (Case A), and has a file or a previous degree course path that has been saved to the database. 

1. The student will launch _Registration Tools_ for the first time and be greeted by a welcome display.
2. The user selects the option to update their degree information by choosing a degree path to load into the system either via .txt file or via one of the saved database entries. 
3. The system displays a list of classes relevant to the user's loaded major(s) that will be visually displayed, and grouped by the class subject. Each class is going to be generated into a class hierarchy (where prerequisites and core classes rank as more important in the earlier stages). 
4. The user goes through each subject and marks the classes which they have completed by clicking on the buttons that are greyed out in order to select what they have completed. 
5. The system updates the course completion flags on each of the courses and re-calls the algorithm to check which classes are eligible to take. 
6. The system is now able to continue to use and update the information originally generated from (Case A), as well as load and override any previous saves with the current session. 

**Postconditions**: The student's data is updated and stored as a JSON list into our local SQLite database that will be able to be reloaded upon any session on that machine.


#### **Case C**: Viewing major/degree progress and potential roadmaps

![Dynamic flowchart diagram of Case C grouped by modules](img/CaseC-Modules.png)

**Figure 5.3** Dynamic flowchart diagram of Case C grouped by modules

**Actor:** *Student*

**Brief Description:** This use case is meant to describe the process of viewing major/degree progress.

**Preconditions**: The student has an intended major with a regenerated degree path that’s been newly created or loaded into the system.

1.  The user launches _Registration Tools_ and clicks on the 'degree roadmap' button.

2.  Upon loading the degree requirements, the system displays the conditions and prerequisites that the student has taken, as well as the conditions that are still required to be eligible for the remaining classes.

3.  The user clicks on the 'create roadmap' button, and the system asks the user for a list of given constraints such as: term to graduate by, maximum number of major courses per term, cost per class, summer quarter inclusion. 

4. The system uses algorithms to generate multiple graduation paths (roadmaps) for the student and displays them in the form of tables of classes that the user can interact with to check off. This is done in the form of buttons labeled with the class names that the class.

5. The student can choose and tailor their graduation path and add selected classes to the “watch list” so that the user can be notified later on. 

**Postconditions**: The generated roadmaps are saved by the system in the form of a .JSON format into a SQLite database that can be loaded into the next session by the user. This information stays consistent until class information is updated or the user puts in different constraints to the road map. 


## 6. References

Ryangurn. “Ryangurn/group1.” GitHub, github.com/ryangurn/group1.


## 7. Acknowledgements

This document is built directly upon a template provided by Anthony Hornof, produced by him in 2019. That template itself was built slightly on another document produced by Stuart Faulk in 2017 as well as other publications.


