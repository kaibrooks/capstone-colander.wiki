# Weekly meeting # 1 6/22

In Attendance:  Mark Faust, Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee, David Yakovlev

Zoë will be the note taker.

## Requirements
### Technical
* No practical limit of students or projects supported by the software, no need to support beyond "reasonable limits" (a word is fine but a byte is too little)
    - Usually there are twice as many projects as can be supported by the number of students
* Teams
    - Students per team can be 3- 7
    - Needs flexibility of 3 or 5 person project to avoid leftovers
* No priorities for parameters except the capstone flag
* The software may choose randomly among alternatives that produce an equally good solution but if so, it must be reproducible.
*  Given: max number of projects, max number of students, max/min #of students per project
* Trade offs and weights (how to get the goodness factor)
    - We define the hard and fast rules that will be used to determine the goodness factor and the weights of parameters in the specification document
    - Total score will be given by each factor that is met (e.g: 100 points per student w/ first choice)
* User Input:
    - 3 CSVs (can be a gui if platform portable)
        - Data set of students (The student CSV file should contain assignment that is treated as fixed
        - Parameters and weights
          - Parameters: the value of things like minimum number of students
          - Weights: the scheme that allows some constraints/rules/objectives to be more important than others and is adjustable by user
        - Optional project list containing a number to indicate the project and a corresponding pair of integers that indicate the minimum and maximum number of students in the project


    -The team can formalize the CSV but needs Mark Approval
* Time constraint less than 30 minutes ideally but no more than 60 minutes to run program

## Definitions:
* **Parameters:** the value of the minimum number of people per team etc
* **Weight:** the scheme that allows some constraints/rules/objectives to be more important than others
* **Constraints:** objectives of the program e.g. A project should have between MINSTUDENTS and MAXSTUDENTS assigned
* **Assignment:** the association of a student to a project (in lay terms they will be a member of the team assigned to that project)
* **Solution:** a set of all assignments made

## Deliverables:
### Client:
* Source code for the program
* Makefile to execute program
* Test cases to verify deliverable
* Checker: separate program to validate solution (could be repeated code  from the scorer function)
### Professor
* wiki w/ everything the team is producing: notes, technical info, repo, documentation, test plan, test cases,  code, etc.
* Requirement document
* Specification document that works as a type of user manual

* The only illegal solution is one where someone isn't assigned a project but all the parameters have a weight
    - Be careful selecting weight

### Requirements: 
* What we want from the project e.g. ability to weight parameters

### Specifications
* How are we going to express requirements? e.g. parameters will be weighted by a GUI

* Different approaches for solution (e.g. genetic algorithm and simulated annealing) that can both run would be higher priority than GUI 
* Ideally with a comparison between implementations
* This could be done with modular code that has an input, output, and solver/scorer module

### Etc
* Project finished by 10-12 weeks August 31st to September 14th


## Action Items

* A Requirement Document due by Friday (6/26) at the latest to be discussed at Monday’s meeting (6/29).
Specifications documented wanted by Wednesday (7/1)

### Suggested additional action items
* Python research 
* Draft schedule for modules include commitments of team members
* Algorithm research
* Send invite to Faust for slack channel
* CSV input data draft

# Team Meeting 6/22
In Attendance: Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee, David Yakovlev

## Notes
* Team meetings: Mondays post-Faust and  Thursdays at 7pm 
* Kai is familiar w/ genetic algorithm feels most comfortable with that so he would prefer to choose this algorithm type

### Linear Programming:
* "stack Queue" give each individual a group going down a list way to create an individual for a genetic algorithm
* IDEs: Kai uses Visual Studio code. David uses PyCharm. Undecided what group will use
* Talked about the logistics of using Docker as a containerization tool.

## Action Items
* Jae: start schedule (Gantt) 
* Kai: Put up example code 
* Bliss: responsible the requirement doc formatting + adding it to the Github also running Kai’s example code to verify that the python environment is up and running
* Zoë: Run Kai’s example code to verify that the python environment is up and running
* David: Research simulated Annealing
* Everyone: add to requirements document to discuss for Thursday’s meeting