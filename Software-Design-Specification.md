# Software Design Specification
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
| 2/13/2020 | sl     | Initial SDS Template |
| 2/13/2020 | sl     | SDS Rough Draft      |
| 2/14/2020 | jg | Updated formatting, Migrated software module descriptions to the appropriate section, added basic acknowledgements, added brief rough draft of software architecture section |
| 2/14/2020 | rg | moving changes over from gd |
| 2/18/2020 | jg | Added to overall design rationale section |
| 2/19/2020 | rg | Adding to operational scenarios |
| 2/20/2020 | om | Adding design rationale to software modules |

## 2. System Overview

This project is designed to be a class registration and planning assistant for University of Oregon students. It provides useful information to the student about which classes are available, how often they are offered, and which classes the student should take in order to make progress towards graduation. Students will also be able to structure a course road map for their college career based on their current status within the major. The program will provide this information by scraping data from classes.uoregon.edu and from the students degree audit or unofficial transcript on Duckweb should they choose to provide it.

## 3. Software Architecture
### Components and Functionality
![Figure 3.1.1 Software Architecture Diagram](https://raw.githubusercontent.com/wiki/ryangurn/regtools/img/SoftwareArchitecture-v1.png)

**Figure 3.1.1** Software Architecture Diagram

Below is the set of components as well as a brief description of their function:

_**Information Accumulation Modules**_
* **Class Web Scraper:** Accesses [classes.uoregon.edu](http://classes.uoregon.edu) to collect information regarding classes offered and the related metadata for the class offering.
* **Major Requirements Scraper:** Accesses [catalog.uoregon.edu](http://catalog.uoregon.edu/majors/) and the related pages to compile metadata for majors, minors, and specialization paths within each department at the University of Oregon. This module will also aid in the collection of the roadmaps for determining a graduation path.
* **Data Processing Scheduler:** This module will handle the triggering and scheduling of the **Class Web Scraper** module and the **Major Requirements Scraper** module. It will ensure that the data is not being queried to often.

**Class and Status Data Store:** This module is a database of courses and their statuses, as well as the user’s course history.

**Background Notification System:** This module will handle receiving updates from the data store and sends user notifications where appropriate. It will handle notifying the user of any sort of notification that might be needed.

_**Student Interaction Center (UI):**_
* **Class Management:** Graphical user interface for listing courses and adding them to a watchlist
* **Long Term Planning:** Assesses and displays major and degree requirements to fulfill and also creates and shows long term roadmaps accordingly

The **Interface Accumulation Modules** will periodically gather and send data to the **Class and Status Data Store**. The **Class and Status Data Store** will be constantly updated and alert the **Background Notification System** as appropriate. The **Student Interaction Center** will take information from the **Class and Status Data Store** for assessment and display to the user.

### Design Rationale

_Maintainability_, more specifically _changeability_, is one advantage of defining a clear flow of data from the **Information Accumulation** components, to the **Data Store**, and finally to the **Student Interaction** modules. For example, if a change to the way the system collects information from _classes.uoregon.edu_ is required, that change can be made independently of other software components. Similarly, changes in the **Student Interaction Center** module do not require significant changes to already existing functions of the **Class and Status Data Store** or **Information Accumulation** modules.

Additionally, the system has a degree of _reliability_ and _fault tolerance_. Though the **Student Interaction Center** module require information from the **Data Store** and the **Data Store** is dependent on data from the **Information Accumulation** module, if an issue in one of the modules cause a failure to provide up-to-date information, other modules can still operate using existing data, and recovering the system would only involve recovery of the component that failed.

## 4. Software Modules

### Information Accumulation Modules

#### Class Web Scraper

**Purpose:** The purpose of this module is to allow the system to capture class information from classes.uoregon.edu and ensure that its properly parsed. This will capture information such as lecture/lab times and course information.

**Interactions:** This module will interact directly with the class and status data store to save the information either to disk or to a location. The class web scraper will also be triggered by the data processing schedule at runtime.

**Rationale:** A module designated for scraping class information is essential because this information is required by the system to accurately provide the student with scheduling solutions. Furthermore since the HTML structure of this website is unique, the parser used to scrape the majors requirements would not be applicable. 

#### Majors Requirements Scraper

**Purpose:** The purpose of this module is to allow the system to collect information in regards to each majors requirements from catalog.uoregon.edu/majors. It will enable the system to determine which classes it should suggest to the student based on their major(s)

**Interactions:** The module will interact directly with the class and status data store to save the information either to disk or to a location. The Majors Requirements Scraper will also be triggered by the data processing schedule at runtime. 

**Rationale:** This module is designated for scraping data pertaining to each majors requirements at the University of Oregon. Furthermore, since the HTML structure of this website is unique, the parser used to scrape the class information would not be applicable. 

#### Data Processing Scheduler

**Purpose:** The purpose of this module is to trigger other modules within the information and accumulation component to perform data retrieval which will be used to update the class & status data store. This allows updates to any data to be done in a clean and concise manner. It operates as a clock to ensure that the correct data is collected at the proper time and stored to the correct location.

**Interactions:** The data processing scheduler will be the code that triggers the class web scraper and the transcript ingestion interface. 

**Rationale:** This module is designed to trigger the **Class Web Scraper** and the **Majors Requirements Scraper** at a specified time interval. It ensures that the data maintained by the **Class & Status Data Store** is up to date with the latest information. 

#### Class & Status Data Store

**Purpose:** The purpose of the Class & Status Data store is to store the relevant data pertaining to the classes the student must or desires to take. In addition to the class itself, this module stores the number of remaining spaces in the class, the time & date of the class, and the instructor of the class. 

**Interactions:** This module consistently receives fresh data from Information Accumulation modules. This allows it to provide the data to the background notification system, in the event a previously full class now has an available spot. Furthermore, it provides the data used by the Student Interaction Center modules. 

**Rationale:** The data collected from the **Information Accumulation Modules** will be converted to JSON format and stored in a SQLite database. This allows the data to be stored in a uniform format in secure location and to be quickly queried.

#### Background Notification System
**Purpose:** This module is here to provide the user with some notification of change of information from classes.uoregon.edu. It will keep track of changes that are recorded by the class web scraper and report those changes in a meaningful way to the user. In most cases this system will just be a daemon that listens in the background as the user is going about their normal life.

**Interactions:** Background notification system relies on the class and status data store to operate properly however it also relies on the data provided by the class web scraper and the transcript ingestion interface. 

**Rationale:** Work in progress

### Student Interaction Center (UI)

#### Long Term Planning

**Purpose:** The long term planning module is designed to provide an effective user interface to the student for planning out their long term goals throughout their college career. It will provide information to the student about what terms to take certain classes and how to evenly spread out their 
computer science classes over four years of education.

**Interactions:** This module will interact with the class and status data store for information about classes provided at the University of Oregon, as well as the student’s degree audit on Duckweb.

**Rationale:** Work in progress

#### Class Management
**Purpose:** The class management system is to aid the student user in determining how many open spots there are in a class, seeing various different options for course scheduling, and gaining and understanding of the information associated with courses.  

**Interactions:** This module will interact with the class and status data store, mainly to gather class information and allow the student user to monitor courses that are of interest. 

**Rationale:** Work in progress

## 5. Operational Scenarios (Use Cases)
#### **Case A First Launch**

* **Preconditions:** A University of Oregon student has logged into DuckWeb and has reviewed their degree guide (Student Menu > Degree Guide - Interactive > "Degree Guide" > Duck ID Login Page > Request Audit > Run Degree Audit > View Audit).

1. The student will launch regtools for the first time and be greeted by a welcome display. 
2. The user will be asked the first time to perform the initial information processing and scraping from classes.uoregon.edu to collect a database.
   1. If a database is already present with the installation then the user will be able to optionally choose the prior one. (This is to prevent the need for an internet connection to run the application)
3. The system will then ask for the student to input some information regarding their degree audit, this will aid in providing accurate information based on the students goals and completed course load.
4. Regtools then processes all of this information, and then saves the students degree information as well as major/degree progress based on the selected course roadmap.
5. The student will be able to continue utilizing the functionality of the application moving forward. 

* **Postconditions:** The student's data has been entered and processed by the application and the student has had the opportunity to re-generate the classes data (from classes.uoregon.edu) or use a predefined database. The student will be able to access the entire application after this case has completed.

#### Case B: Adding courses to the watchlist

* **Preconditions:** The student has identified a class that they wish to monitor and receive notifications regarding. The student is already inside the regtools application and has completed the steps in (Case A).

1. The student clicks on the menu bar and will see an option for viewing the watchlist.
2. The student then is shown a list of courses that are on the watch list and the student will see a button to give the ability to add a class to the watchlist.
3. The student can manually provide the course code or the CRN to add it in.
4. The student will see a button that has the ability to save the information into regTools.

* **Postconditions:** Regtools will monitor for changes to that course based on the (CRN) and provide insight to the student based on changes in availability for seats in the couse. 

**Case C**: Importing new degree information.

* **Preconditions**: The student has finished new courses since first completing (Case A), and has a file or a previous degree course path that has been saved to the database. 
1. The student will launch RegTools for the first time and be greeted by a welcome display.
2. The user selects the option to update their degree information by choosing a degree path to load into the system either via .txt file or via one of the saved database entries. 
3. The system displays a list of classes relevant to the user's loaded major(s) that will be visually displayed, and grouped by the class subject. Each class is going to be generated into a class hierarchy (where prerequisites and core classes rank as more important in the earlier stages). 
4. The user goes through each subject and marks the classes which they have completed by clicking on the buttons that are greyed out in order to select what they have completed. 
5. The system updates the course completion flags on each of the courses and re-calls the algorithm to check which classes are eligible to take. 
6. The system is now able to continue to use and update the information originally generated from (Case A), as well as load and override any previous saves with the current session. 

* **Postconditions**: The student's data is updated and stored as a JSON list into our local SQLite database that will be able to be reloaded upon any session on that machine. 


**Case D**: Class availability notifications

* **Preconditions**: A student has courses in their waitlist list that are constantly being monitored and the application is open and running. 
 
* The user launches regTools and leaves it open. If RegTools is minimized, it’s still considered to be open and able to run periodic data application information.

* regTools periodically checks “classes.uoregon.edu", and updates its course database with the latest seat and class information, taking account available seats and potentially new classes offered. 

* When a class that is on the watchlist meets the seat requirement (NumberOfSeats > 0), the system will alert the user with a notification popup on the system window. This will also be followed with a notification sound that plays if the user has the system minimized. 
	
The following conditions will be checked periodically on a timer and will check for the following conditions pertaining to any classes on the class watch list: 
* A course has become full and no longer has any seats open for registration
The number of open seats in a course has fallen to a specified threshold
* A course has become available again when it was previously full (due to added seats or students dropping)

The student may click on the notification alert (prompting them to add or check a class) and the system will open up the web address for DuckWeb for the user where the user can sign into their class.

* **Postconditions**: After notification has been acknowledged, and after a course is no longer on the watchList, RegTool’s periodic course checking continues to proceed as long as the system is running (Including cases where there are no classes on the wait list).  


## 6. References
Work in progress
## 7. Acknowledgements

This document is built directly upon a template provided by Anthony Hornof, produced by him in 2019. That template itself was built slightly on another document produced by Stuart Faulk in 2017 as well as other publications.


