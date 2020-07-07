# Capstone Colander Requirements

### <ins> Background: </ins>

Every year, the Electrical and Computer Engineering capstone program coordinator makes assignments of students to capstone teams. They base these assignments on student&#39;s expressed preferences as well as other criteria. The coordinator currently does this manually using a spreadsheet. They attempt to create a solution (an assignment of every student to project) that prioritizes constraints such as &quot;prefer teams of four students&quot;, &quot;attempt to give students their first choice of a project if possible&quot;, &quot;don&#39;t assign more than one non-native English speaker to a team&quot;, etc. The coordinator violates constraints when either necessary (e.g., occasionally have teams of 3 or 5 members because the number of students is not a multiple of 4) or when they believe it offers a better solution overall (e.g., 6 students list the same project for their first choice, so 1-2 students will not get their first choice project).

However, this method is slow, labor-intensive, and lacks a measurable scoring mechanism to determine the solution&#39;s quality. Furthermore, this system does not inherently possess a rigorous, repeatable decision-making methodology.

We propose a solution that automates this task by developing a program to assign students to capstone projects algorithmically. The user supplies a CSV (.csv) file with the students, their group selections, constraints, and other relevant information. The program outputs a file with each student&#39;s group assignment, as well as a score representing the quality of the overall solution.

### <ins> Definitions: </ins>
* _Constraint_

    A goal or restriction that the program will attempt to satisfy when generating a solution.
  - Example: Assign a student their first project preference.

- _Parameter_

    A user-adjustable value used by a constraint. Not all constraints do not have parameters, as they either pass or fail outright. The program will not run if the user does not supply the necessary parameters.
  - Example: A project should have between M and N students per team, where M and N are parameters.

- _Weight_

    A user-adjustable reward for the algorithm accomplishing a given constraint. The program will not run without a provided set of weights if the user does not specify them. Higher weights correspond to the algorithm putting more emphasis on meeting those constraints.

  - Example: If the algorithm assigns a student to their first choice, it receives a reward of X points.
  - Example: If the algorithm assigns too many students to a group, it receives a penalty of Y points.
- _Solution_

    An output of the program: an assignment of students into groups. The algorithm runs through many solutions, scores them, and presents the highest-scoring solution to the user.
  - A &quot;valid solution&quot; is one where each student has an assignment, irrespective of any other constraint.
- _Assignment_

    The placement of a student into a project group, as determined by the program or by user input.
- _Score_

    A value assigned to a solution, as the sum of the rewards granted by meeting its constraints, minus the sum of the penalties granted by failing to meet constraints. A higher score corresponds to a &quot;better&quot; solution (ie, a solution which satisfies more constraints or constraints with more weight). Unless expressed otherwise, &quot;score&quot; refers to the highest score given to the generated solution. In the event multiple algorithms develop solutions, we shall list the score for each algorithm, in a directly-comparable manner. References to the &quot;quality&quot; or &quot;goodness&quot; of a solution refer to this score. References to a &quot;reward&quot; or &quot;penalty&quot; increase or decrease this score.
- _Option_

    A user-adjustable value which does not alter an algorithms score.
  - Example: The user changes the name of the output file.

- _Data Format_

    Each CSV file accepts three different sets of data that can be allowed, required, or recognized by the software:
  - Allowed: Set of data untouched by the software (eg. global)
  - Required: Set of data needed to run the software (eg. parameters, constraints)
  - Recognized: Set of data used if included, but not required (eg. optional parameters)

### <ins> Deliverables </ins>

Successful completion of this project will deliver the following deliverables:

- Source code for the program
- Makefile
- Test cases to verify the deliverables
- Checker: a separate program to validate the solution (could be repeated code from the scorer function)

Deliverables shall be rendered within ten (ten) weeks of approval of this document.

### <ins> Requirements List </ins>

_Shall:_

- Assign all students to capstone projects.

    The program shall assign all students to projects. It shall do so in the way that generates the highest score. We shall penalize the solution for violating constraints.

  - A "valid solution" must satisfy this requirement.
  - The algorithm shall violate any other constraints if necessary to create a valid solution.

- Accept a required Student .csv file.

    The first line of each CSV file contains a header line which the program uses for interpreting the remaining lines of the file. The header line identifies the fields and order of the fields in the subsequent lines. The program permits any field name not exceeding 256 characters. Uncrecognized fields are simply ignored, or in the case of the student CSV file, copied unchanged to the output. Some field names are required, others are optional. The user shall not duplicate names of the labels present in this document, as the program reserves those names. We describe these labels under each CSV input file description below:

  - Each line would contain the following for each student:
    - A unique student identification number. Header label: **studentID**
    - Their GPA. Header label: **studentGPA**
    - An English as a second language (ESL) speaker flag. Header label: **studentESL**
      - To note a student as an ESL student, the user shall list a '1' in this column.
      - A zero or empty field denotes the student is not an ESL student.
    - Their project preferences, 1 through n. Header label: **studentChoice1** , **studentChoice2** , … **studentChoiceN**
    - A flag prioritizing this student&#39;s first project choice. Header label: **studentPriority**
      - To prioritize this student, the user shall list a '1' in this column.
      - A zero or empty field denotes this student does not receive preferential placement
    - Any disallowed group members for that student. Multiple student entries permitted. Header label: **studentAvoid1** , **studentAvoid2** , … **studentAvoidN**
      - The user shall list that other student's unique identification number here



- Accept a required Project .csv file.

    This file contains a list of projects and their associated information, such as project number. The program requires a header for each column, listed in bold next to each entry.

  - Each line would contain the following for each project
    - Project Identifier. Header label: **projectID**
    - Minimum number of students for each project. Header label: **minStudents**
    - Maximum number of students for each project. Header label: **maxStudents**

- Accept a required User Settings .csv file containing the following information

    This file contains various user-customizable settings and the rewards granted to the algorithm for adhering to different constraints. In this CSV, each parameter exists on a separate row, with a min value, max value, and points to accomplish said constraints as a header. The  label for each of these entries exists on the first column of this file. These constraints have a combination of minimum range, maximum range, and points associated with them, which we detail below. The program shall ignore unused parameter data.

  - Label: **teamSize**
    - Parameters used: Min (minimum students on a team), Max (max students on a team), Points
    - The program uses this parameter in the absence of any project-specific team size.

  - Label: **GPA**
    - Parameters used: Min (minimum GPA cutoff), Points

  - Label: **ESLStudents**
    - Parameters: Max (maximum ESL students per team), Points

  - Label: **priorityStudent**
    - Parameters: Points

  - Label: **firstChoicePoints**
    - Parameters: Points

  - Acceptable range of size of students in an assigned group.
    Header labels: **minSize**, **maxSize**
      - The user may overwrite on a per-project basis through the projects .csv file (minStudents, maxStudents)




- Accept data from the user other than that mentioned above in the above .csv files, though the program shall only consider the above data when producing a solution. This additional data shall not have a header name that matches any name already in use by the program.
- Produce an output (.csv file) spreadsheet with the group assignment.
  - The software shall output a .csv file identical to the input, only with the additions of the group assignments for each student.
  - The software shall provide the score of such assignment to the user.
- Run with a maximum time of 1 hour.
  - The algorithm shall complete its computations within one hour, measured after the last user interaction after execution of the main program.
- Warn if only an invalid solution exists.
  - The software shall alert the user if the inputs or settings do not allow it to output a solution that assigns all students to a group.
- Warn and/or stop execution if input data is missing or insufficient.
  - The software shall alert the user if data in the input .csv files is missing, possesses the wrong data format, or has an invalid value. For severe data errors or critical missing data, such that the program would not produce a reliable or useful result, the program shall also terminate.
    - Example: The program shall warn the user if the input is missing a max runtime. 
    - Example: The program shall warn and terminate if the input is missing a unique student identification number.
    - Example: The program shall warn and terminate if any student identification numbers are not unique.
- Output some measurable metric or &quot;score&quot; for the assignment.
- The program shall assign rewards based on parameters in the settings.csv file. This file shall come with default rewards established through testing. The program shall respect user modification to these values.
- The header label where the program or user lists the student assignment is **assignment**. If this field is not present in the students .csv, the program shall create it.

- Operate in two modes: 'Assignment' mode and 'Scoring mode'
  - In 'Assignment' mode, the program shall assign students to projects, as previously described.
  - In 'Scoring' mode, the program shall score an assignment provided by the user, using the same mechanisms that the program uses to score its own solutions.

- Have the following user-adjustable parameters:
  - Weights (Points awarded for...)
  - &quot;Time cutoff&quot; for the algorithm to produce a solution
  - Desired number of students assigned to a project
  - The number of students assigned to a project with a user-defined GPA
  - The maximum number of English as a Second Language (ESL) students per project.

- Have the following user-adjustable weights:
  - Student project preference score
  - The number of students assigned to a project under a user-defined GPA
  - Number of students per project
  - Maximum number of ESL students for a project
- The program shall accept user-customized names for the input CSV files.
  - For purposes of this project, we refer to files as &quot;students.csv&quot;, &quot;settings.csv&quot;, and &quot;projects.csv&quot;, though these names are user-customizable.

_Should:_

- Develop the program in either C or Python.
- Break early if there is no improvement in score after some known time.

_May:_

- Have GUI for user interaction.
- Implement multiple algorithms.