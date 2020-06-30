# Capstone Colander Requirements

### <ins> Background: </ins>

Every year, the Electrical and Computer Engineering capstone program coordinator makes assignments of students to capstone teams. They base these assignments on student&#39;s expressed preferences as well as other criteria. The coordinator currently does this manually using a spreadsheet. They attempt to create a solution (an assignment of every student to project) that prioritizes constraints such as &quot;prefer teams of four students&quot;, &quot;attempt to give students their first choice of a project if possible&quot;, &quot;don&#39;t assign more than one non-native English speaker to a team&quot;, etc. The coordinator violates constraints when either necessary (e.g., occasionally have teams of 3 or 5 members because the number of students is not a multiple of 4) or when they believe it offers a better solution overall (e.g., 6 students list the same project for their first choice, so 1-2 students will not get their first choice project).

However, this method is slow, labor-intensive, and lacks a measurable scoring mechanism to determine the solution&#39;s quality. Furthermore, this system does not inherently possess a rigorous, repeatable decision-making methodology.

We propose a solution that automates this task by developing a program to assign students to capstone projects algorithmically. The user supplies a CSV file with the students, their group selections, constraints, and other relevant information. The program outputs a file with each student&#39;s group assignment, as well as a score representing the quality of the overall solution.

### <ins> Definitions: </ins>
* _Constraint_

    A goal or restriction that the program will attempt to satisfy when generating a solution.
  - Example: Assign a student their first project preference
  - Example of a binary constraint: Did a student get their first choice?

- _Parameter_

    A user-adjustable value which dictates the values by which the algorithm considers a constraint met. Binary constraints do not have parameters, as they either pass or fail outright. The program will not run if the user does not supply the necessary parameters.
  - Example: Minimum and maximum students per team.

- _Weight_

    A user-adjustable reward for the algorithm accomplishing a given constraint. The program will NOT run without a provided set of weights if the user does not specify them. Higher weights correspond to the algorithm putting more emphasis on meeting those constraints.

  - Example: If the algorithm assigns a student to their first choice, it receives a reward of 50 points.
  - Example: If the algorithm assigns too many students to a group, it receives a penalty of 300 points.
- _Solution_

    An output of the program: an assignment of students into groups. The algorithm runs through many solutions, scores them, and presents the highest-scoring solution to the user.
  - A &quot;valid solution&quot; is one where each student has an assignment, irrespective of any other constraint.
- _Assignment_

    The placement of a student into a project group, as determined by the program
- _Score_

    A value assigned to a solution, as the sum of the rewards granted by meeting its individual constraints, minus the sum of the penalties granted by failing to meet constraints. A higher score corresponds to a &quot;better&quot; solution (ie, a solution which satisfies more constraints or constraints with more weight). Unless expressed otherwise, &quot;score&quot; refers to the highest score given to the generated solution. In the event multiple algorithms develop solutions, we shall list the score for each algorithm, in a directly-comparable manner. References to the &quot;quality&quot; or &quot;goodness&quot; of a solution refers to this score. References to a &quot;reward&quot; or &quot;penalty&quot; increases or decreases this score.
- _Option_

    A user-adjustable value which does not alter the score of the program.
  - Example: The user changes the name of the output file.

### <ins> Deliverables </ins>

Successful completion of this project will deliver the following deliverables:

- Source code for the program
- Makefile
- Test cases to verify the deliverables
- Checker: a separate program to validate the solution (could be repeated code from the scorer function)

### <ins> Requirements List </ins>

_Shall:_

- Assign all students to capstone projects

  - If a solution does not satisfy this requirement, we do not consider it valid.
  - The algorithm shall violate any other constraints if necessary to create a valid solution.

    The program shall assign all students to projects. It shall do so in the best way possible (ie, the way that generates the highest score). The solution shall bepenalized for violating constraints.

- Accept a required Student .csv file

    This file contains a list of students, and their associated information. A header for each column is required for the program to properly function, which can be seen in bold next to each entry.

  - Each line would contain the following for each student:
    - A unique student identifier. Header: **student\_id**
    - Their GPA. Header: **student\_gpa**
    - An English as a second language (ESL) speaker flag. Header: **student\_esl**
    - Their project preferences, 1 through n. Header: **student\_choice\_1** , **student\_choice\_2** , … **student\_choice\_n**
    - A flag prioritizing this student&#39;s first project choice. Header: **student\_priority**
    - Any disallowances for that student. Multiple student entries permitted. Header: **student\_avoid\_1** , **student\_avoid\_2** , … **student\_avoid\_n**

- Accept a required Project .csv file

    This file contains a list of projects and their associated information. A header for each column is required for the program to properly function, which can be seen in bold next to each entry.

  - Each line would contain the following for each student
    - Project Identifier. Header: **project\_id**
    - Minimum number of students for each project. Header: **min\_students**
    - Maximum number of students for each project. Header: **max\_students**

- Accept a required User Settings .csv file containing the following information

    This file contains various user-customizable settings, as well as the rewards granted to the algorithm for adhering to different constraints. A header for each column is required for the program to properly function, which can be seen in bold next to each entry.

  - Points awarded for assigning a number of students within the project range.

    Header: **weight\_team\_size**

  - Points awarded for giving each student their first choice.

    Header: **weight\_first\_choice**

  - Points awarded for having more than n students with a low GPA per project.

    Header: **weight\_max\_GPA\_threshold**

  - Points awarded for having more than n ESL students per project

    Header: **weight\_max\_esl**

  - Run-time of program.

    Header: **max\_runtime**

  - Global minimum project GPA threshold

    Header: **global\_project\_GPA\_threshold**

  - Maximum number of ESL students per project.

    Header: **max\_esl**

- Accept CSV files that contain information other than the aforementioned, though the program shall only consider the aforementioned data when producing a solution (e.g., a column with a student&#39;s favorite color may be listed, but the algorithm ignores this data).
- Produce an output (.csv file) spreadsheet with the group assignment
  - The software shall output a .csv file identical to the input, only with the additions of the group assignments for each student and the solution score.
  - The software shall provide the score of such assignment.
- Run with a maximum time of 1 hour
  - The software shall complete its run within one hour, measured after the last user interaction after execution of the main file.
- Warn if only an invalid solution exists
  - The software shall alert the user if the inputs and/or settings do not allow it to output a solution which assigns all students to a group.
- Output some measurable metric or &quot;score&quot; for the assignment
- The program shall assign rewards based on parameters in the parameter.csv file, parameter.csv comes with default rewards established through testing. The program shall respect user modification to these values.

- Have the following user-adjustable parameters:
  - The above weight vectors (Points awarded for…)
  - &quot;Time cutoff&quot; for the algorithm to produce a solution
  - Desired number of students assigned to a project (target)
  - The number of students assigned to a project with a user-defined GPA range

- The maximum number of English as a second language (ESL) students per project

- Have the following user-adjustable weights:
  - Student project preference
  - GPA mixing (eg, group GPA)
  - Number of students per project (score)
  - Maximum number of ESL students for a project
- The program shall accept user-customized names for the input CSV files.
  - For purposes of this project, we refer to files as &quot;students.csv&quot;, &quot;settings.csv&quot;, and &quot;projects.csv&quot;, though these names are user-customizable.

_Should:_

- Develop the program in either C or Python.
- Break early if there is no improvement in score after some known time
- Increase a students second project choice priority if they do not get their first selection

_May:_

- Have GUI for user interaction
- Implement multiple algorithms

### <ins> Field Names </ins>

- **Settings.csv**
  - _Parameters_
    - global\_project\_GPA\_threshold
    - weight\_max\_GPA\_threshold
    - weight\_first\_choice
    - weight\_priority\_choice
    - max\_esl
    - weight\_max\_esl
    - weight\_team\_size
  - _Options_
    - max\_runtime
- **Projects.csv**
  - _Data_
    - project\_id
  - _Parameters_
    - min\_students
    - max\_students

- **Students.csv**
  - _Data_
    - student\_id
    - student\_gpa
    - student\_esl
    - student\_choice\_1
    - student\_choice\_n
    - student\_avoid\_1
    - student\_avoid\_n
    - student\_priority
    - student\_assignment

### <ins> Constraints </ins>

- **Student Identification**
  - Description: Unique student identification number
  - Related Parameters: None
- **Range of accepted students**
  - Description: Acceptable range of size of students in an assigned group
  - Related Parameters:
    - Min. number of students
    - Max. number of students
- **No more than n number of students with the low GPA**
  - Description: n number of students who does not pass the low GPA threshold
  - Related Parameters:
    - GPA threshold
    - Max number of students allowed in below threshold
  - Field Name:
- **First Choice Priority Flag**
  - Description: Student&#39;s first choice of project
  - Related Parameters:
    - Flag to indicate this student should receive their first choice
  - Field Name: PrefFirstChoice
- **Disallowances**
  - Description: Other students that one would not work with
  - List of unique identifiers for each student a student can not be paired with
  - Field Name: Avoid1, Avoid2, AvoidN
- **Project preferences**
  - Description: Student&#39;s preferred choices of projects
  - Related Parameters:
    - 1 to n list of projects
  - Field Name: Choice1, Choice2, ChoiceN
