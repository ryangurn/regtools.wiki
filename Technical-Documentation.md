# Technical Documentation

|Authors|Key|
|---|---|
|Ryan Gurnick|rg|
|Joseph Goh|jg|
|Samuel Lundquist|sl|
|Mason Sayyadi|ms|
|Owen McEvoy|om|


## 1. Technical Documentation Revision History

|Date|Author|Description|
|---|---|---|
| 03/06/2020 | jg | created initial document with placeholder sections |
| 03/06/2020 | jg | added starter information to sections 3 and 4 |



## 2. Installation and Execution Instructions

**_FIXME_**


## 3. Software Dependencies

The system, regTools, is built entirely upon Python and packages from the Python Standard Library.

The most significant components from the Python Standard Library that have been use are listed below:

* [**tkinter:**](https://docs.python.org/3/library/tkinter.html)

  The entirety of the system's graphical user interface is built using tkinter, Python's built-in interface to the Tk GUI toolkit.

* [**sqlite3:**](https://docs.python.org/3/library/sqlite3.html)

  The system's **Class Data and Status Store** is built and managed using SQLite and is therefore accessed and manipulated using the sqlite3 package.

* [**json:**](https://docs.python.org/3/library/json.html)

  Most information in the **Class Data and Status Store** is structured in JSON (JavaScript Object Notation) using the json package.

* [**html.parser:**](https://docs.python.org/3/library/html.parser.html)

  The **Class Web Scraper** module uses html.parser to automatically parse the course information displayed at <http://classes.uoregon.edu/> for processing into the **Class Data and Status Store**.

* [**_TODO:_**](https://youtu.be/d0bJZGZ0s8U)

  Add additional Python Standard Library package links and brief descriptions as necessary.


## 4. Required Versions of Components

The system is designed to run on **Python 3.7** and **3.8** as well as the Python Standard Library packages that that comes bundled with those versions. Compatibility with other versions of Python, older or newer, is not guaranteed nor to be expected.

The system is designed to run specifically on **macOS \[target-OS-version\]**. (Again, compatibility with different operating systems or macOS versions is not guaranteed nor to be expected.)


## 5. Relationship Between Files


## 6. Breakdown of Files