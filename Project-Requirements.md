# Capstone Colander Requirements

### <ins> Background: </ins>
Every year, the Electrical and Computer Engineering capstone program coordinator makes assignments of students to capstone teams. They base these assignments on student's expressed preferences as well as other criteria. The coordinator currently does this manually using a spreadsheet. They attempt to create a solution (an assignment of every student to project) that prioritizes constraints such as "prefer teams of four students", "attempt to give students their first choice of a project if possible", "don't assign more than one non-native English speaker to a team", etc. The coordinator violates constraints when either necessary (e.g., occasionally have teams of 3 or 5 members because the number of students is not a multiple of 4) or when they believe it offers a better solution overall (e.g., 6 students list the same project for their first choice, so 1-2 students will not get their first choice project).

However, this method is slow, labor-intensive, and lacks a measurable scoring mechanism to determine the solution's quality. Furthermore, this system does not inherently possess a rigorous, repeatable decision-making methodology.

We propose a solution that automates this task by developing a program to assign students to capstone projects algorithmically. The user supplies a spreadsheet with the students, their group selections, constraints, and other relevant information. The program outputs a file with each student's group assignment, as well as a score representing the quality of the overall solution.

### <ins> Definitions: </ins>
* _Constraint_

    A desired output for the program. The program will attempt to satisfy as many of the constraints as possible.
Example:  Assign a student their first project preference
Example of a binary constraint: Did a student get their first choice?

* _Parameter_

    A user-adjustable setting which dictates the values by which the algorithm considers a constraint met. Binary constraints do not have parameters, as they either pass or fail outright. The program will not run if the user does not supply the necessary parameters.
Example: Minimum and maximum students per team.

* _Weight_

    A user-adjustable reward for the algorithm accomplishing a given constraint. The program will run with a default set of weights (set by the developers through testing) if the user does not specify them. Higher weights correspond to the algorithm putting more emphasis on meeting those constraints.
    * Example: If the algorithm assigns a student to their first choice, it receives a reward of 50 points.
    * Example: If the algorithm assigns too many students to a group, it receives a penalty of 300 points.

* _Solution_

    An output of the program: an assignment of students into groups. The algorithm runs through many solutions, scores them, and presents the highest-scoring solution to the user.
    * A “valid solution” is one where each student has an assignment, irrespective of any other constraint.

* _Assignment_

    The placement of a student into a project group, as determined by the program

* _Score_

    A value assigned to a solution, as the sum of the rewards granted by meeting its individual constraints, minus the sum of the penalties granted by failing to meet constraints. A higher score corresponds to a “better” solution (ie, a solution which satisfies more constraints or constraints with more weight). Unless expressed otherwise, “score” refers to the highest score given to the generated solution. In the event multiple algorithms develop solutions, we shall list the score for each algorithm, in a directly-comparable manner. References to the “quality” or “goodness” of a solution refers to this score. References to a “reward” or “penalty” increases or decreases this score. 

* _Option_

    A user-adjustable setting which does not alter the score of the program.
    * Example: The user changes the name of the output file.

### <ins> Deliverables </ins>
Successful completion of this project will deliver the following deliverables:

* Source code for the program
* Makefile or similar “one-click” solution to execute the program
* Test cases to verify the deliverables
* Checker: a separate program to validate the solution (could be repeated code from the scorer function)

### <ins> Requirements List </ins>
_Shall:_
 * Assign all students to capstone projects
    * If a solution does not satisfy this requirement, we do not consider it valid.
    * The algorithm shall violate any other constraints if necessary to create a valid solution.

    The program shall assign all students to projects. It shall do so in the best way possible (ie, the way that generates the highest score). The program shall be penalized for violating constraints.

* Accept a required Student .csv file

    This file contains a list of students, and their associated information.
    * Each line would contain the following for each student:
        * A unique student identifier
        * Their GPA
        * An English as a second language (ESL) speaker flag
        * Their project preferences, 1 through n
        * A flag prioritizing this students first project choice
        * Any disallowances for that student

* Accept a required Project  .csv file

    This file contains a list of projects and their associated information
    * Each line would contain the following for each student
        * Project Identifier
        * Minimum number of students for each project
        * Maximum number of students for each project

* Accept a required User Settings .csv file containing the following information
This file contains various user-customizable settings, as well as the rewards granted to the algorithm for adhering to different constraints.
    * Weight of assigning a number of students within the project range
    * Weight of giving each student their first choice
    * Weight of having more than n students with a low GPA per project
    * Weight of having more than n ESL students per project
    * Run-time of program
    * Maximum number of students with a low GPA per project
    * Maximum number of ESL students per project

* Produce an output (.csv file) spreadsheet with the group assignment
    * The software shall output a .csv file identical to the input, only with the additions of the group assignments for each student and the solution score.
    * The software shall provide the score of such assignment.
* Run with a maximum time of 1 hour
    * The software shall complete its run within one hour, measured after the last user interaction after execution of the main file.
* Warn if only an invalid solution exists
    * The software shall alert the user if the inputs and/or settings do not allow it to output a solution which assigns all students to a group.
* Output some measurable metric or “score” for the assignment
* Possess a “default” set of weights that are used when not provided by the user
    * The program shall assign rewards based on systems developed during development, in the absence of specific user input.
* Have the following user-adjustable parameters:
    * The above weight vectors
    * “Time cutoff” for the algorithm to produce a solution
    * Desired number of students assigned to a project (target)
    * The number of students assigned to a project with a user-defined GPA range
* The maximum number of English as a second language (ESL) students per project 
* Have the following user-adjustable weights:
    * Student project preference
    * GPA mixing (eg, group GPA)
    * Number of students per project (score)
    * Maximum number of ESL students for a project

_Should:_
* Develop the program in either C or Python.
* Break early if there is no gain in performance after some known time
* Increase a students second project choice priority if they do not get their first selection

_May:_
* Have GUI for user interaction
* Implement multiple algorithms



| Parameters                           | Description                                                                 | Variable Type       | Range       |
|--------------------------------------|-----------------------------------------------------------------------------|---------------------|-------------|
| Student Name                         | Name                                                                        | String              |             |
| Student Identifier                   | eg. PSU ID#                                                                 | Integer             |             |
| GPA                                  | Grade point average of the student                                          | Real                | 0.00 - 4.00 |
| Max Students Below GPA Threshold     | Maximum students below the GPA threshold                                    | Integer             | 0 - n       |
| GPA Threshold                        | The minimum GPA for a project                                               | Real                | 0.00 - 4.00 |
| ESL Flag                             | Student is a non-native speaker                                             | Boolean             |             |
| Project Preferences                  | Project choice                                                              | Integer             | 1 - n       |
| Project Priority Flag                | Flag to indicate algorithm should prefer this students selection            | Boolean             |             |
| Project Identifier                   | Project # and name                                                          | (Integer or String) | (Real)      |
| Target range of students per project | User defined                                                                | Integer             | 1 - n       |
| Disallowances                        | Students not allowed together                                               | Integer             | 16 bit      |
| Target number of low GPA students    | Number of students that have a low GPA that are allowed in the same project | Integer             | 1 - n       |
| Target number of ESL students        | Maximum number of ESL students that are allowed in the same project         | Integer             | 1 - n       |