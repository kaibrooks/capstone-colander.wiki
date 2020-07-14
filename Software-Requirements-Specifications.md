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

[IEEE Recommended Practice for Software Requirements Specifications. Accessed 2020-07-01. Published by IEEE](http://www.cse.msu.edu/~cse870/IEEEXplore-SRS-template.pdf)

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
   2.4. Constraints, Assumptions and Dependencies  
3. Specific requirements  
4. Appendix   
5. Internal Specification  
    5.1. Genetic Algorithm Background  
        5.1.1. The steps to a genetic algorithm  
    5.2. Pseudo-Coded and Solution Analysis  
        5.2.1. State Space Complexity  
        5.2.2. Scoring a Solution  
        5.2.3. Loading and Writing a CSV  
        5.2.4. Git Methodology  
        5.2.5. Unit Testing  
        5.2.6. Integration Testing  
        5.2.7. Requirements.txt  
        5.2.8. Makefile  
## 2. Overall description

### 2.1 Product perspective

#### System interfaces

- The project shall include a Makefile which will check for and download missing libraries necessary to run this program.
- The &quot;requirements.txt&quot; file contains the libraries the makefile searches for
- An example of code for this file listed in the appendix.
- This system shall run on macOS 10.5.15

#### User interfaces
- The program’s user interfaces that list the files required by the user to operate either Assignment or scoring mode are listed in the current version 
  of Requirements uploaded on the project Wiki.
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
        - Default: **io/students.csv**
      - `-p` for the project file
        - Default: **io/projects.csv**
      - `-u` for the user settings file
        - Default: **io/settings.csv**
      - `-o` for the output file name
        - Default: **io/assignment.csv**
      - `-a` for 'Assignment' mode, which assigns students from the students.csv file with the projects in the projects.csv file, using settings from the 
        settings.csv file. It outputs this score to assignment.csv
      - `-c` for 'Scoring' mode, which reads a pre-populated "assignment" field in the students.csv file, and displays the score for the assignment 
        through the terminal.
      - If the user does not specify which mode to run the program in (neither `-a` nor `-c` used), the program will run in 'Assignment' mode.
      - If the user specifies both modes when running the program (both `-a` and `-c` used) be it intentionally or unintentionally, the program will run in 'Assignment' mode.
      
  - Example:
    - Student file is named _students.csv_,
    - Project file is named _projects.csv_
    - User settings file is named _settings.csv_  
    - Student assignment output file is named _assignment.csv_

'Assignment' mode command with optional output flag:
```
./capstone-colander -a -s students.csv -p projects.csv -u settings.csv -o myoutput.csv
```
'Scoring' mode command:
```
./capstone-colander -c -s students.csv -p projects.csv -u settings.csv
```
'Default' run command (as described in [&#167;2.1](#'operations')):
```
./capstone-colander
```

  - Program output
      - The output file will contain all the fields found in the input student.csv file, with the addition of a new column that shows the projectID of 
        the project the student has been assigned to.
      - The program will print to the terminal the score for a selected CSV file.
      - If no solution is found, the program&#39;s terminal will display an error to the user.
      - If required data in one of the provided CSV files is invalid or missing, the program will terminate, and the terminal will display the error.
      - The programs terminal will display warnings about missing data fields.

#### Site adaptation requirements

The user shall run the included makefile to install the correct libraries and Python interpreter that the software requires.

2.2 Product functions

- The user should be able to run the program by running the main script of the program and including the three CSV file names with their flags (see &#39;Operations&#39;). Once selected, the program will run its algorithm and outputs the best solution of capstone team assignments based on the scores. The program then saves the results of the program to a user-named CSV and notifies the user of the end of operation.
- The user can also choose an existing CSV file that already contains capstone team assignments by using the appropriate -c flag. The program will then only score teams based on weights found in the setting csv file and will not create any new assignments.

- The user should be able to do the following functions:
  - Run the makefile and install any external dependencies (such as pip)
  - Run the program using the command in &#39;Operation&#39;, supplying the necessary CSV&#39;s, with all their required data
- The program should be able to perform the following functions:
  - Assign capstone projects to a list of students
  - Calculate a score for its assignment
  - Calculate a score for students in previously assigned capstone project
  - Assign students using a genetic algorithm
  - Obey the max run time.
  - Assign every student to capstone projects.
  - Output the calculated score representing the quality of the solution.

- Output csv:
  - Output CSV file contains the information from the Student csv appended with the students&#39; project assignments, either in a new or existing **assignment** column. The results include the assignment of capstone projects to students.
  - An example of the output file is in the appendix.
- Capstone team assignment and scoring
  - The user supplies required CSV files and flags.
  - The user adjusts user-defined parameters.
  - The user chooses to adjust optional parameters.
  - The software runs its algorithm.
  - The software runs within its selected run-time.
  - The software completes assigning students to groups.
  - The software completes calculating scores for each team.
  - The software calculates the overall score.
  - The software compares overall score to other iterations.
  - The software outputs its best iteration to the output file user chooses (or a default filename if none selected).
  - The software completes its operation and notifies the user.

- Scoring:
  - The user supplies the required CSV file to be scored and selects the mode. The software then runs the CSV through an algorithm if mode 'Assignment' is selected before scoring or scores an existing CSV if mode 'Scoring' is selected.

### 2.3 User characteristics

We wrote this program for, and intend its use to be by, faculty members at Portland State University in charge of creating capstone group assignments. However, anyone wanting to create group assignments that use the same required fields and constraints in this software can also use the program. We recommend a minimal amount of experience with running python scripts for the user but this knowledge is not specifically required.

### 2.4 Constraints, Assumptions and Dependencies

- Constraints
  - The program is open source and uses the GPL 3.0 license. The program is developed for individual use on personal workstations and intended for academic use. The developers have not tested the software in a commercial setting, or any other environment outside the scope of this project&#39;s intended use.
- Assumptions
  - The software assumes the following:
    - The number of students the user provides is fewer than 2^64.
    - The number of projects the user provides is fewer than 2^64.
      - The developers intend this program to assign fewer than 300 students to fewer than 120 projects, though it has the capacity to handle up to the 
        aforementioned limits. Assignments outside of this range may not perform optimally.
    - The user can set any desired run-time, though we calibrate the software&#39;s internal algorithm to try converging on a result within one hour, 
      so performance outside this limit is outside the scope of testing. This timing is hardware-dependent, but we will time it on similar hardware to 
      the Sponsor&#39;s own.
      - The program shall stop execution at the next available stopping point after it reaches the run-time cutoff. This might involve waiting for a 
        loop to finish before terminating, for example.
- Dependencies
  - Python 3.8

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

## 5. Internal Specification

### 5.1 Genetic Algorithm Background

A genetic algorithm is a type of algorithm that morphs its strategy over time to seek an optimal solution. It&#39;s called a genetic algorithm because it emulates the way organisms in nature recombine DNA during breeding, resulting in offspring better fit for their environment. As in life, genetic algorithms recombine their solution strategies, with the better members &#39;DNA&#39; carrying forward to future generations. Optimally, each generation performs slightly better than the previous, and over thousands of generations, the algorithm converges on a solution.

Genetic algorithms work in these stages:

1. Attempt a solution to a problem and receive a score for that solution (also called &#39;fitness&#39;)
2. Select the best performing members to become parents
3. Breed a new generation
4. Repeat until some set limit (generations, time, etc.)

We will explore each of those stages in detail, but first, it&#39;s essential to know what the algorithm produces. Let&#39;s look at how this works in biology, then link it back to computer science. I&#39;m going to make some gross simplifications here, so Biologists may want to avert their oculus uterque:
- In nature, we have a population of animals
- Each population has many members — many individual animals)
- Each animal has a chromosome (DNA), which determines its features.

Axioms:
- Animals with &#39;better&#39; DNA succeed in life more than ones with &#39;worse&#39; DNA
- The animals with the &#39;better&#39; DNA breed a new generation of members with &#39;better&#39; DNA
- Over time, the population&#39;s DNA improves, and the animals succeed more each generation

Likewise, for genetic algorithms:

A genetic algorithm starts with a population of members, each one just being a single solution (encoded as a chromosome) to a problem. Each member attempts a solution and receives a score. The highest-scoring members &#39;breed&#39; a new population by recombining and multiplying their solutions. Over time, the algorithm improves.

A chromosome is just an array with some arbitrary data in it. Generally, we use numbers or binary, and we use some system to &#39;decode&#39; the output from the algorithm into a useful solution. Genetic algorithms produce strings of data and receive a score. Higher scores cause the algorithm to produce strings more like those; lower scores cause the algorithm to produce strings less like those. It&#39;s up to the developers to create an encoding scheme and a scoring mechanism that makes sense for the specific program.

Big note: Genetic algorithms do not &#39;care,&#39; nor do they &#39;know&#39; what problem they&#39;re solving. The algorithms produce many different chromosomes, receive a score for each one, and then make more chromosomes that are more or less like the last ones.

Let&#39;s take a look at an individual member&#39;s chromosome (or as we call it in this project, a solution). For this project, we&#39;re telling the algorithm to produce chromosomes consisting of integers. Let&#39;s look at an example of one:

[1 7 6 7 3 11 2 7 3 2 2 1…]

This output isn&#39;t much use to us, (i.e., &quot;what does it mean?&quot;). We need to develop an encoding scheme to turn that chromosome into a solution we can use.

For our encoding scheme, let&#39;s assume that each value represents a project number, and each entry represents a student (listed in some arbitrary order). So, we would decode the above chromosome like so:

| Student 1&#39;s Assignment | Student 2&#39;s Assignment | Student 3&#39;s Assignment | Student 4&#39;s Assignment | Student 5&#39;s Assignment | …Student N&#39;s Assignment |
| --- | --- | --- | --- | --- | --- |
| 1 | 7 | 6 | 7 | 11 | … |

In this example, the &#39;solution&#39; this chromosome proposed was:
- Assign Student 1 to Project 1
- Assign Student 2 to Project 7
- Assign Student 3 to Project 6
- Assign Student 4 to Project 7
- Assign Student 5 to Project 3
- …and so on

Let&#39;s emphasize the fact that this is an arbitrary encoding method. We could easily use a different approach or a different data type. For instance, if we used binary instead of decimal, we would encode each &#39;student&#39; as a 4-bit representation).

The encoding method is just so we, the developers, can make sense of the type of data a genetic algorithm outputs, and apply it in a useful way.

A chromosome is an output from the genetic algorithm. We often use the term chromosome and solution interchangeably, though, on a more technical level, a chromosome is an output, a solution is an interpretation of a chromosome into a useful result (in this case, project assignments).

### 5.1.1 The steps to a genetic algorithm

#### 1) Attempt a solution to a problem and receive a score

The first step in each generation is to have each member attempt their solution and receive a score. Each member has a chromosome. So the chromosomes might look like this (we truncate this example, the chromosome would have a length equal to the number of students):

| Chromosome | Student 1&#39;s Assignment | Student 2&#39;s Assignment | Student 3&#39;s Assignment | Student 4&#39;s Assignment | Student 5&#39;s Assignment |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 7 | 6 | 7 | 11 |
| 2 | 2 | 3 | 6 | 1 | 4 |
| 3 | 3 | 11 | 4 | 7 | 4 |

To receive a score, we devise some scoring method to reward the algorithm for following certain constraints. Again, to reiterate, the algorithm does not know or understand these constraints or scoring mechanisms; it gets a score and does more or less of something.

In our case, we want to reward the algorithm for giving students their first picks (among other things, but let&#39;s stick with this for now). Let&#39;s say these were the following students&#39; choices:

| Student | Choice 1 | Choice 2 | Choice 3 | Choice 4 | Choice 5 |
| --- | --- | --- | --- | --- | --- |
| Student 1 | 3 | 1 | 4 | 11 | 2 |
| Student 2 | 7 | 3 | 9 | 2 | 5 |
| Student 3 | 6 | 4 | 11 | 2 | 1 |

Chromosome 1 assigned (from the previous table):
- Student 1 to Project 1
- Student 2 to Project 7
- Student 3 to Project 6

Let&#39;s assume a reward of 100 points for Choice 1, 80 for Choice 2, 60 for Choice 3, etc. Here are the scores for the first three students of Chromosome 1:
- Project 1 is Student 1&#39;s second choice: 80 points
- Project 7 is Student 2&#39;s first choice: 100 points
- Project 6 is Student 3&#39;s first choice: 100 points
- Total: 280 points

Using this same method, we calculate that
- Chromosome 1 receives (80 + 100 + 100) = 280 points
- Chromosome 2 receives (20 + 80 + 80) = 180 points
- Chromosome 3 receives (100 + 60 + 80) = 240 points

In reality, each chromosome would have a placement for each student. A population has 100 or more chromosomes, so we write some scoring function to perform this calculation for us, and return that value to the algorithm.

#### 2) Select the best scoring members to become parents

Once each chromosome receives a score, the algorithm selects the best members to recombine their chromosomes and create a new generation. This selection is usually some percentage of the total population, such as the top half or third.

In the above example, we can see that Chromosome 1 and 3 were the best performers, and 2 was the worst. Again, in reality, we would have 100 or more of these chromosomes, each with a score. Also, we would select members to become parents with a more probability-based method, known as Roulette Selection.

For the members that didn&#39;t get selected, it&#39;s the end of the road for them. That solution doesn&#39;t continue to the next generation, effectively wiping it out of the population. Better luck next time.

#### 3) Breed a new generation

Now that we have the highest scoring members, it&#39;s time to recombine them to form a new generation. To visualize this, let&#39;s take Chromosome 1 and 3 from the above and recombine them.

Genetic algorithms employ a few different methods to combine chromosomes, but for this example, let&#39;s use a &#39;one-point method.&#39; In this method, the chromosomes split at a random point, and recombine together, half of one, half of the other. Here&#39;s an example, breaking after the first data point:

| Parent Chromosome | Data Point 1 | Data Point 2 | Data Point 3 | Data Point 3 | Data Point 4 |
|-------------------|--------------|--------------|--------------|--------------|--------------|
| 1                 | 1            | 7            | 6            | 7            | 11           |
| 3                 | 3            | 11           | 4            | 7            | 4            |
| New               | 3            | 11           | 4            | 7            | 4            |

Decoding this example, the &#39;solution&#39; the new chromosome proposes is:
- Assign Student 1 to Project 1
- Assign Student 2 to Project 7
- Assign Student 3 to Project 4
- Assign Student 4 to Project 7
- Assign Student 5 to Project 4

Scoring this new example gives us
- Project 3 is Student 1&#39;s first choice: 100 points
- Project 7 is Student 2&#39;s first choice: 100 points
- Project 6 is Student 3&#39;s first choice: 100 points
- Total: 300 points

In this entirely coincidental and not-at-all planned example, this new member has a much better score than the previous members. Parents recombine chromosomes this way, repeatedly until the population reaches the original points again (that is, if the population started with 100 members, it will always &#39;breed back up&#39; to that number).

Note on scoring: In addition to individual scores, we also compute group-based scores to ensure we have appropriate group sizes. For these calculations, we use a second scoring round that applies a reward or penalty to the chromosome&#39;s score. For instance, we might read the entire chromosome, and note how many times a specific number appears (i.e., how many times a chromosome put somebody into a given group). If it&#39;s outside some parameter, we apply a penalty to the score.

#### 4) Repeat

The genetic algorithm repeats this process until some predefined stopping point (number of generations, time, score, etc.).

In the end, we present the best chromosome of the best member of the last generation as our final calculated solution.

Because selection and breeding are somewhat random, it&#39;s entirely possible (and expected) that many new members won&#39;t improve on the previous generation. That&#39;s okay because we have a large population and repeat the scoring, selection, and breeding process thousands of times. Not all members turn out to have useful chromosomes, but those with useful chromosomes get selected and slowly inch the overall population toward better and better solutions. As in nature, evolution doesn&#39;t happen with drastic changes from generation to generation; it involves tiny improvements over hundreds or thousands of generations that result in considerable improvements over time.

### 5.2 Pseudo-Code and Solution Analysis

#### 5.2.1 State Space Complexity

- Let n be the number of students
- Let m be the number of possible projects

The state space complexity for this problem is of a factorial nature, classified as NP-complete. As such, direct computation of a usefully-sized input is impossible (see footnote 1) in any practical amount of time. As such, we must create an algorithm that employs search heuristic methodology.

For the primary algorithm, we use a genetic algorithm. Our problem is of the class of combinatorial optimization problems, and we elect to use a genetic algorithm for its use in similar problems of this class and complexity.

### 5.2.2 Scoring a Solution

#### Equation for calculating an individual student score:

- LET num\_projects = the total number of possible projects
- LET p\_max = the number of points awarded for a &quot;first pick&quot;
- LET assignment\_choice = the assignment choice (eg, second choice, i = 2)
- individual\_score = p\_max - (p\_max / num\_projects)\*(assignment\_choice - 1)

Ex: 5 projects, 100 points, getting first pick:

= 100 - (100/5)\*(1-1)

= 100 - 0

= 100 points

Ex: 5 projects, 100 points, getting third pick:

= 100 - (100/5)\*(3-1)

= 100 - (20) \* 2

= 100 - 40

= 60 points

To find the total score for the solution, multiply by the number of students:

total\_score = individual\_score \* num\_students

### 5.2.3 Loading and Writing a CSV
We use [Pandas](https://pandas.pydata.org/) to handle CSV files, and this reduces loading, writing, and exporting to three commands:
```
READ\_CSV file.csv
UPDATE newdata
TO\_CSV newfile.csv
```
### 5.2.4 Git Methodology

We follow a master -> dev -> feature methodology.

Feature branches are untested, where code-in-progress exists. Developers shall commit new code to a feature branch and submit pull requests when moving code between branches.

The Dev branch is where code that passed unit testing exists.

The Master branch is where code that passed unit testing and integration testing exists.

[![Git Workflow Diagram](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/git.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/git.png)
_Git Workflow Diagram_

#### 5.2.5 Unit Testing

Code shall go through unit testing before merging to dev. Each Python script includes its own unit test, test\_[filename].py (with the exception of standard libraries). We reference these unit tests in test documentation. Before merging to dev, the associated branch shall pass all unit tests.

#### 5.2.6 Integration Testing

Code shall go through integration testing before merging to master. The nature of these integration tests depend on which files exist in master at the time of the pull request. These integration tests and their results shall be detailed in the test plan and confirmed prior to approving the merge request. One other user must approve pull requests; that user is responsible for validating the performed tests.

#### 5.2.7 Requirements.txt

The file contains all the required libraries for this program, one per line. Both the makefile and Docker read this file to create the development and running environment required. Developers shall add new libraries to it as needed throughout the project.

#### 5.2.8 Makefile

This file shall download any required libraries listed in &#39;requirements.txt&#39; above.

Example:
```
requirements: requirements.txt.out
requirements.txt.out: requirements.txt
pip install -r requirements.txt | tee requirements.txt.out
```
***

###### _[1](#sdfootnote1anc) Unproven, and beyond the scope of this project. Should someone prove this incorrect, this algorithm becomes effectively obsolete._