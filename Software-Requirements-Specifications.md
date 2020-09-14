# Software Requirement Specification

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to outline the functionality of the software developed in this project, its inputs and outputs, data types, data formats, constraints, algorithms, and intended usage.

We recommend this document to the user of this software, or to anyone who wishes to fork the project or provide additional development.

### 1.2 Scope

We are producing the software, &quot;Capstone Colander&quot; (sometimes written as &quot;capstone-colander&quot;).

This software will take lists of capstone projects, students, student&#39;s project preferences, and other information, and assign students to capstone project groups based on this data. It will also &quot;score&quot; this assignment, or another user-provided assignment. This project will present such groups to the Capstone Advisor to assist in the capstone group selection process.

This project&#39;s intended use is as a tool to assist the Capstone Advisor in creating capstone groups. At present, the Capstone Advisor creates these groups by hand, which is a lengthy, labor-intensive process, and lacks a mechanism to determine the quality of the resultant assignment.

The objective of this project is to automate the process of creating and evaluating these capstone groups, saving the Capstone Advisor time and providing a method of objectively scoring the capstone project group assignments.

### 1.3 Definitions, acronyms, and abbreviations

**Capstone, Capstone Project:**

_A multi-term project which students of Portland State University complete during their senior year as a requirement for graduating the Electrical and Computer Engineering program. Similar to a Senior Thesis._

**Capstone Advisor:**

_A professor or other adjunct faculty member tasked with overseeing the Capstone Project, including selecting possible projects, making group assignments, and rendering grades._

**CSV, .csv:**

_Comma Separated Values. A spreadsheet-like file format which the software uses as an input and output data source._

### 1.4 References

[IEEE Recommended Practice for Software Requirements Specifications. Accessed 2020-07-01. Published by IEEE.](http://www.cse.msu.edu/~cse870/IEEEXplore-SRS-template.pdf)

### 1.5 Overview

The rest of the Software Requirements Specification contains detailed information on the usage of this software.

The Software Requirements Specification is organized as follows:

1. Introduction  
    1.1. Purpose  
    1.2. Scope  
    1.3. Definitions, acronyms and abbreviations  
    1.4. References  
    1.5. Overview  
2. Overall description  
    2.1. Product perspective  
       2.1.1. System interfaces  
       2.1.2. User interfaces  
       2.1.3. Software interfaces  
       2.1.4. Operations  
   2.2. Product functions  
   2.3. User characteristics  
   2.4. Constraints and Assumptions
3. Specific requirements  
4. Appendix   

## 2. Overall description

### 2.1 Product perspective

#### System interfaces

- The project shall include a Makefile which will check for and download missing libraries necessary to run this program.
- The &quot;requirements.txt&quot; file contains the libraries the makefile searches for.
- An example of code for this file listed in the appendix.

#### User interfaces
- The current version of the Requirements document (available on the project wiki) describes the files required by the program to operate in either assignment or scoring mode.
  - An example of the students.csv file can be found in the appendix

#### Software interfaces

  - macOS
    - Version 10.15.5 (Catalina)
  - macOS Terminal.app
    - Version 2.1.0
  - Python 3.8
    - Source: [https://www.python.org/downloads/release/python-383/](https://www.python.org/downloads/release/python-383/)
  - Use of the Makefile requires [Pip](https://pip.pypa.io/en/stable/)
  - For ease of deployment, the user may clone / download this software with a compatible browser with internet access. However, internet access is not specifically required, so long as the system running the software contains the required packages, interpreter, programs, and operating system previously described.

#### Operations
  - Running the program
    - Invoke the program from the terminal by running the shell script, `capstone-colander`, using the arguments below. If the user omits the file name 
      flags below, the program will use the default names:
      - `-s` for the student file
        - Default: **students.csv**
      - `-p` for the project file
        - Default: **projects.csv**
      - `-u` for the user settings file
        - Default: **settings.csv**
      - `-o` for the output file name
        - Default: **assignment.csv**
      - `-a` for 'Assignment' mode, which assigns students from the students.csv file with the projects in the projects.csv file, using settings from the 
        settings.csv file. It outputs this score to assignment.csv
      - `-c` for 'Scoring' mode, which reads a pre-populated "assignment" field in the students csv file, and displays the score for the assignment 
        through the terminal.
      - `-b` for the optional flag to enable 'score breakdown' output, which displays the breakdown of scores calculated by each constraint in the 
        scoring module
      - If the user does not specify which mode to run the program in (neither `-a` nor `-c` used), the program will run in 'Assignment' mode.
      - If the user specifies both modes when running the program (both `-a` and `-c` used), the program will run in 'Assignment' mode.
      - `-mutation` to specify the mutation probability value used by the genetic algorithm. Must be in a range of 0.0 - 1.0
        - Default: **0.02**
      - `-population` to specify the population size used by the genetic algorithm. Must be an integer greater than 0
        - Default: **100**
      - `-elite` to specify the elite ratio value used by the genetic algorithm. Must be in a range of 0.0 - 1.0
        - Default: **0.01**
      - `-crossover` to specify the crossover probability value used by the genetic algorithm. Must be in a range of 0.0 - 1.0
        - Default: **0.5**
      - `-parents` to specify the parents portion value used by the genetic algorithm. Must be in a range of 0.0 - 1.0
        - Default: **0.02**
            
  - Example:
    - Student file is named _students.csv_,
    - Project file is named _projects.csv_
    - User settings file is named _settings.csv_  
    - Student assignment output file is named _assignment.csv_

'Assignment' mode command:
```
./capstone-colander -a -s students.csv -p projects.csv -u settings.csv -o myoutput.csv
```
'Scoring' mode command:
```
./capstone-colander -c -s students.csv -p projects.csv -u settings.csv
```
'Scoring' mode command with score breakdown enabled:
```
./capstone-colander -c -b -s students.csv -p projects.csv -u settings.csv
```
'Default' run command (as described in [&#167;2.1](#'operations')):
```
./capstone-colander
```

  - Program output
      - The output file will contain all the fields found in the input student.csv file, with the addition of a new column that shows the projectID of 
        the project the student has been assigned to.
      - The program will print to the terminal the score for a selected CSV file and also print score breakdown if the user enables the optional 'score 
        breakdown' flag.
      - If no solution is found, the program&#39;s terminal will display an error to the user.
      - If required data in one of the provided CSV files is invalid or missing, the program will terminate, and the terminal will display the error.
      - The programs terminal will display warnings about missing data fields.

#### Site adaptation requirements

The user shall run the included makefile to install the correct libraries and Python interpreter that the software requires.

### 2.2 Product functions

- The user should be able to run the program by running the main script of the program and including the three CSV file names with their flags (see &#39;Operations&#39;). Once selected, when running in 'Assignment Mode using the `-a` flag, the program will run its algorithm and outputs the best solution of capstone team assignments based on the scores. The program then saves the results of the program to a user-named CSV and notifies the user of the end of operation.
- The user can also choose an existing CSV file that already contains capstone team assignments by using the `-c` flag. The program will then only score teams based on weights found in the setting csv file and will not create any new assignments.
- If the user provides a projects csv file with missing data in any of the minTeamSize or maxTeamSize fields for any of the projects, that field will be auto-populated using the value in the min or max teamSize field found in the settings csv.
- The user may also enable ‘score breakdown’ by using the optional `-b` flag. The program will display scores related to the constraints which are individually calculated in the scoring module. When enabled, either in ‘Assignment’ or ‘Scoring’ mode, the individual score will be displayed followed by the total score.

- The user is able to do the following:
  - Run the makefile and install any external dependencies (such as pip)
  - Run the program using the command in &#39;Operation&#39;, supplying the necessary CSVs, with all their required data
  - Adjust user-defined parameters through the settings.csv file
- The program is able to perform the following functions in 'Assignment' mode:
  - Assign every student to a capstone project using a genetic algorithm
  - Calculate and output a score representing the quality of the solution
  - Output score breakdown if the optional flag is enabled
  - Output the best assignment solution to the user selected output file (or a default filename if none selected)
  - Obey the max effort value
- The program is able to perform the following functions in 'Scoring' mode:
  - Calculate and output a score representing the quality of the solution
  - Output score breakdown if the optional flag is enabled 

- Output csv:
  - Output CSV file contains the information from the Student csv appended with the students&#39; project assignments, either in a new or existing column with a header labeled **assignment**. The results include the assignment of capstone projects to students.
  - An example of the output file is in the appendix.


### 2.3 User characteristics

We wrote this program for, and intend its use to be by, faculty members at Portland State University in charge of creating capstone group assignments. However, anyone wanting to create group assignments that use the same required fields and constraints in this software can also use the program. We recommend a minimal amount of experience with running python scripts for the user but this knowledge is not specifically required.

### 2.4 Constraints and Assumptions

- Constraints
  - The program is open source and uses the GPL 3.0 license. The program is developed for individual use on personal workstations and intended for academic use. The developers have not tested the software in a commercial setting, nor any other environment outside the scope of this project&#39;s intended use.
- Assumptions
  - The software assumes the following:
    - The number of students the user provides is fewer than 2^64.
    - The number of projects the user provides is fewer than 2^64.
      - The developers intend this program to assign fewer than 300 students to fewer than 120 projects, though it has the capacity to handle up to the 
        aforementioned limits. Assignments outside of this range may not perform optimally.
    - The user can set any desired effort value, though we calibrate the software&#39;s internal algorithm to try converging on a result within one hour, 
      so performance outside this limit is outside the scope of testing. This timing is hardware-dependent, but we will time it on similar hardware to 
      the Sponsor&#39;s own.
      - The program shall stop execution at the next available stopping point after it reaches the run time determined by the effort value. This might involve waiting for a 
        loop to finish before terminating, for example.


## 3. Specific requirements

[![Top Level Diagram](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/toplevel.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/toplevel.png)
_Top Level Diagram_

#### Internal Data Structures for Capstone-Colander

- Imported CSV data will be stored in these structures.
- Structures are meant to be generic and will be translated to specific Python data structures in the future.

**Project Data**

- pid, (Project ID), primary key
- name, string
- maxTeamSize, int, range 1 to n
- assignedStudentsList, array of assignedStudent data, range 0 - n

Note:

- All columns except for assignedStudentsList are imported from a csv.
- Extra columns may be added by users, these will be returned in the csv output.

**Student Data**

- sid, (Student ID), primary key
- name, string
- studentChoiceN, int
- assignedProjectsList, array of assignedProject objects, range 0 - n
- studentGPA, float,
- priorityProject, pid (this would replace the priority flag to simplify assignments)
- eslFlag, boolean

Note:

- All columns except for assignedProjectsList are imported.
- Extra columns may be added by users, these will be returned in the csv output.

**assignedProject Data**
- pid

**assignedStudent Data**
- sid
- choiceN, int, (the student&#39;s choice rank for this project 1,2,3, etc.)

[![Main Program Diagram](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/uml.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/uml.png)
_Main Program Diagram._

## 4. Appendixes

#### Sample: students.csv
[![Sample students.csv](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/example1.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/example1.png)
In this sample, the &#39;assignment&#39; column exists and is blank. The program will put student group assignments in this column if it exists, or create this column if it doesn't. In 'Scoring' mode, the user shall fill out this column with the desired projects for scoring.

[![Sample assignment.csv](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/example2.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/example2.png)
This sample shows the example 'assignment.csv' file which shows that "assignment" column is filled with group assignments.