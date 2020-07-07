# Meeting Notes 7/6

In Attendance: Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee David Yakovlev

### Tasks that need to be worked on:

- Load\_csv.py needs to be modified to upload and save variables from the settings.csv
- Test cases need to be brainstormed
- We eventually need a Logic flow diagram for greedy algorithm (UML diagram)
- A final round of editing needs to be done for the Specification Document before it can be sent out for critique

### Action Items for this week:

- David: working on encoder
- All: Draft test cases
- Kai: encoder
- Jae: scoring function
- Bliss: scoring function
- Zoë: Logic flow for greedy algorithm

## Team Meeting

In Attendance: Mark Faust, Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee David Yakovlev

### Requirements Doc

- Field names for csv need to be in camel-case for the header
- The group needs to come to a decision about what to do with partial assignments in assignment mode
- The term &quot;binary constraints&quot; is not applicable to the program some constraints rely on parameter some do no that is the distinction that needs to be made
- Complete input file is required for student.csv (the user must include unique student id, gpa, etc), except for ESL and first choice priority flags where if they are excluded the program should assume the field is false
- csv
  - each parameter was said to be a separate column according to the requirements doc however, a table is acceptable we just need to adjust the requirements to reflect the change

### Data structure and interface for csv

- The load\_csv.py function to read in the students.csv uses the Panda library
- It opens a file and returns an error value if no file is found
- The code reads the entire file and creates data structure indexed by name and line
  - Individual values are returned as a string
- The data gets imported into a data frame: which is essentially 2D array of strings that are traverse via name or coordinate value
- The library has the ability to only partial load a file
- New data or columns can be appended to the structure

### Specification Document:

- System Interfaces section should include information about the installations of libraries via makefile
  - Also could include a footnote about what the make file would do
- Changes can be made to specifications during development due to unforeseen circumstances
  - Just make sure that everyone is aware of the changes and has given approval
    - In the real world a sign-off sheet would be used to keep track of revisions and who has approved what
- Do we need to rationalize our choice in algorithms for solving this problem?
  - Yes but you don&#39;t need more than a paragraph

### Test Plan:

- Kai&#39;s example test plan for Csv reader unit test
  - An objective should be included in the description
    - In this case you could say &quot;this is intended to test the ability to load, read and write to/from a csv
  - The pass/fail columns need to be cleaned up
  - Step 4 leading slash typo needs to be fixed
  - The test case needs to list where the students.csv is located and where the output file will be created
  - The test case needs to specify exactly what the result should be &quot;files should be identical except Xyz&quot;
  - The type box should specify the type of test e.g Unit tests, error tests, stress tests, etc
- Tests could be evaluated visually for our project however if the test is more robust you might need to use excel macros or Unix utilities
- Test plan
  - Should specifies type of tests needed
  - Includes list of required utilities
- Implementing the test plan should result in dozens of students.csv and settings.csv to cover all the test cases
- ECE-411 test plan has examples of iterative test plans
- Example test case: 4 students where 2 have low gpas what happens?
  - This test case would compare gpa threshold weight to project size weights
  - A similar comparisons for other constraints should also be done
- Create scorer first to make testing easier
- Testing should be broken down into testing for assignments vs testing for scoring

### Gantt chart

- Parameters have values not weights
- Add milestone for project Req accepted and Specs finished
- Scoring module depends on specifications and reading Inviting csv completion
- If a task takes more than 5 days break it down further into smaller tasks
- Scoring module should work like the actual program (minus ability to make assignment)
- Task to add:
  - Develop command line parsing
  - Document explaining how the encoder works
    - This could be a chapter w/ in the specifications document
- Rename Integration testing to imply that task includes integrating the encoder and decoder and testing those modules with the genetic algorithm functions
- Add a milestone for scoring module testing

### Miscellaneous

- The weekly reports do not need to have meetings listed on them only the tasks you completed from the schedule
- The team should think about rotating meeting notes
- Optimization Algorithm
  - We could use the Greedy algorithm for first seeding
  - We could randomly assign students for first seeding

## Action Items

- Assign upcoming tasks from Gantt chart
- Revise Gantt chart with notes from today&#39;s meeting
- Finish Requirements document by tomorrow
- Finish specifications document in the next couple of days

## Team Meeting Notes

In Attendance: Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee David Yakovlev

- Kai found a genetic algorithm library for python
- The group decided that we will not accept partial assignments in assignment mode as the user can just set the priority flag and weight it as such that the flag will not be ignored
- The group decided that the ESL flag will be indicated by a &quot;1&quot; if English is the student&#39;s non-native language or a &quot;0&quot; if English is their native language and if no 0 or 1 is found the program will treat them as a native English speaker

### Action Items:

- Zoë: responsible for test plan
- Kai: upload genetic algorithm library to github
- David and Kai: discuss plan for decoder/encoder