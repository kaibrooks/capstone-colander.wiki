# Capstone Colander Requirements

### <ins> Background: </ins>

Every year, the Electrical and Computer Engineering capstone program coordinator makes assignments of students to capstone teams. They base these assignments on student&#39;s expressed preferences as well as other criteria. The coordinator currently does this manually using a spreadsheet. They attempt to create a solution (an assignment of every student to project) that prioritizes constraints such as &quot;prefer teams of four students&quot;, &quot;attempt to give students their first choice of a project if possible&quot;, &quot;don&#39;t assign more than one non-native English speaker to a team&quot;, etc. The coordinator violates constraints when either necessary (e.g., occasionally have teams of 3 or 5 members because the number of students is not a multiple of 4) or when they believe it offers a better solution overall (e.g., 6 students list the same project for their first choice, so 1-2 students will not get their first choice project).

However, this method is slow, labor-intensive, and lacks a measurable scoring mechanism to determine the solution&#39;s quality. Furthermore, this system does not inherently possess a rigorous, repeatable decision-making methodology.

We propose a solution that automates this task by developing a program to assign students to capstone projects algorithmically. The user supplies three CSV (.csv) files with one containing student information. The second containing project information and a third containing user settings. The program outputs a file with each student&#39;s group assignment, as well as a score representing the quality of the overall solution.

### <ins> Definitions: </ins>
* _Constraint_

    A goal or restriction that the program will attempt to satisfy when generating a solution.
  - Example: Assign a student their first project preference.

- _Parameter_

    A user-adjustable value used by a constraint. The program will not run if the user does not supply the necessary parameters.
  - Example: A project should have between M and N students per team, where M and N are parameters.

- _Weight_

    A user-adjustable reward for the algorithm accomplishing a given constraint. The program will not run without a provided set of weights. Higher weights correspond to the algorithm putting more emphasis on meeting those constraints.

  - Example: If the algorithm assigns a student to their first choice, it receives a reward of X points.
  - Example: If the algorithm assigns too many students to a group, it receives a penalty of Y points.
- _Solution_

    An output of the program: an assignment of students into groups. The algorithm generates many solutions, scores them, and presents the highest-scoring solution to the user.
  - A &quot;valid solution&quot; is one where each student has an assignment, irrespective of any other constraint.
- _Assignment_

    The placement of a student into a project group, as determined by the program or by user input.
- _Score_

    A value assigned to a solution, as the sum of the rewards granted by meeting its constraints, minus the sum of the penalties granted by failing to meet constraints. A higher score corresponds to a &quot;better&quot; solution (ie, a solution which satisfies more constraints or constraints with more weight). Unless expressed otherwise, &quot;score&quot; refers to the highest score given to the generated solution. In the event multiple algorithms develop solutions, we shall list the score for each algorithm, in a directly-comparable manner. References to the &quot;quality&quot; or &quot;goodness&quot; off a solution refer to this score. References to a &quot;reward&quot; or &quot;penalty&quot; increase or decrease this score, either directly or through a mathematically comparable adjustment.
- _Option_

    A user-adjustable value which does not alter an algorithm's score.
  - Example: The user changes the name of the output file.

- _Data Format_

    Each CSV file accepts three different sets of data that can be allowed, required, or recognized by the software:
  - Allowed: Set of data unused by the software
  - Required: Set of data needed to run the software (eg. parameters, constraints)
  - Recognized: Set of data used if included, but not required (eg. optional parameters)

### <ins> Deliverables </ins>

Successful completion of this project will deliver the following deliverables:

- Source code for the program
- Makefile
- Test cases to verify the deliverables

Deliverables shall be rendered by September 14th.

***

### <ins> Requirements List </ins>

_Shall:_

- Assign all students to capstone projects.

    The program shall assign all students to projects. 

  - A "valid solution", where every student is assigned, must satisfy this requirement.
  - The algorithm shall violate any other constraints if necessary to create a valid solution.

- Output a valid solution that generates the highest score possible.
  - The solution's score is penalized for violating constraints.

- The program shall accept user-customized names for the input CSV files.
  - For purposes of this project, we refer to files as &quot;students.csv&quot;, &quot;settings.csv&quot;, and &quot;projects.csv&quot;.

- The program shall allow user-customizable names for the output CSV file.

- **Accept a required Student (students.csv) file.**

   The first line of each CSV file is a header line which the program uses for interpreting the remaining lines of the file. The header line identifies the fields and order of the fields in the subsequent lines. The program permits any field name not exceeding 256 characters. Unrecognized fields are simply ignored, or in the case of the student CSV file, copied unchanged to the output. The user shall not duplicate names of the labels present in this document, as the program reserves those names. This file contains column headers labeled **“studentID”** for a unique student number, **“studentGPA”** for a student’s GPA, **“studentChoice1”** for indicating a student’s first choice of project, and **"studentAvoid"** for one studentID that this student prefers not to group with. We describe these labels in detail below.

| Field Name            | Description                        | Variable Type | Accepted Values |
|-----------------|------------------------------------|---------------|------------------------|
| studentID       | A unique number representing an individual student                    | Integer       | 0 - 2^64 |
| studentGPA      | Grade point average of the student | Float          | 0.00 - 4.00            |
| studentESL      | Student is a non-native speaker. Empty field sets value to 0   | Boolean    | True, False, blank        |
| studentChoiceN* | Student's choice of projects                     | Integer       | 1 - 2^64                  |
| studentPriority | Flag to indicate the student gets their first project choice. Empty field sets value to 0      | Boolean       | True, False, blank                |
| studentAvoid    | Other studentID this one cannot group with      | Integer       | 0 - 2^64 |

\* The software accepts multiple columns of these types, labeled 1-N

- Description:
  - An English as a second language (ESL) speaker flag. Header label: **studentESL**
     - To note a student as an ESL student, the user shall list a 'True' in this column.
     - A 'False' or empty field denotes the student is not an ESL student.
  - Their project preferences, 1 through n. Header: **studentChoice1**, **studentChoice2**, … **studentChoiceN**
     - studentChoice1  is a required column, more are optional.
  - A flag prioritizing this student&#39;s first project choice. Header label: **studentPriority**
     - To prioritize this student, the user shall list a 'True' in this column.
     - A 'False' or empty field denotes this student does not receive preferential placement
  - Any disallowed group members for that student. Disallowed student represented by their studentID. One student entry permitted. Header label: **studentAvoid**
     - The user shall list that other student's studentID number here.
     - This column header is required but the field is not required for any student.

- **Accept a required Project (projects.csv) file.**

    This file contains a list of projects and their associated information, such as project number. The program requires a header for each column. The file contains a column header called **“projectID”** that lists a unique project number.

| Field Name        | Description                            | Variable Type | Accepted Values |
|-------------|----------------------------------------|---------------|---------------|
| projectID   | A unique number representing a specific project                       | Integer       | 1 - 2^64 |
| minTeamSize | Minimum number of students for project | Integer       | 1 - 2^64 |
| maxTeamSize | Maximum number of students for project | Integer       | 1 - 2^64 |
- Description:
  - Minimum number of students for each project. Optional field. Header label: **minTeamSize**
  - Maximum number of students for each project. Optional field. Header label: **maxTeamSize**
  - minTeamSize and maxTeamSize are fields that are not required for this file but recognized. If these fields have missing values, the program shall default to the corresponding value of teamSize from the User Settings file.

- **Accept a required User Settings (settings.csv) file containing the following information**

    This file contains various user-customizable settings and the rewards granted to the algorithm for adhering to different constraints. In this CSV file, each constraint exists on a separate row. It contains column headers for minimum value, labeled **“min”**, and maximum value labeled **“max”** for constraints. It additionally includes points used when scoring for the associated constraints, labeled **“points”**. The label for each of these entries exists on the column of this file labeled **“name”**. Not all entries use every parameter, and we note their use below. The program shall ignore unused parameter data.

| Field Name                | Description                                                                                                                                                                 | Variable Type | Accepted Values |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|-----------------|
| teamSize              | Target team size for each team                                                                                                                                              | Integer       | 1 - 2^64        |
| lowGPAThreshold          | GPAs below this cutoff qualify as "low GPA"s                                                                                                                                           | Float         | 0.00 - 4.00     |
| maxLowGPAStudents   | Maximum number of students allowed onto a project with a GPA below lowGPAThreshold                                                                                              | Integer       | 1 - 2^64        |
| maxESLStudents        | Maximum ESL students allowed per team                                                                                                                                       | Integer       | 1 - 2^64        |
| effort            | Number representing the maximum duration the algorithm runs before outputting the best solution, with ranges roughly representing 'instantaneous' to 'run overnight'                                                                                                                                     | Integer       | 1 - 100        |
| weightMaxLowGPAStudents | Score for having fewer students with a low GPA than maxLowGPAStudents                                                                                                | Integer       | 0 - 2^64        |
| weightMaxESLStudents          | Score for having fewer ESL students than maxESLStudents per project                                                                                                         | Integer       | 0 - 2^64        |
| weightMinTeamSize        | Score for team size being equal to or greater than the minimum project size                                                                                                | Integer       | 0 - 2^64        |
| weightMaxTeamSize        | Score for team size being equal to or less than the maximum project size, as long as the minimum teamSize condition is met                                                                                                | Integer       | 0 - 2^64        |
| weightStudentPriority | Score for giving a student with the studentPriority flag their first choice project                                                                                      | Integer       | 0 - 2^64        |
| weightStudentChoice1     | Score for giving a student their first choice. The program will reward a diminishing score not to exceed this value to assignment of subsequent choices. | Integer       | 0 - 2^64        |
| weightAvoid           | Score for not placing a student with a listed disallowed student.                                                                                                         | Integer       | 0 - 2^64        |

- The table below shows each constraint used in the program and the associated parameters and the name of the score for the corresponding constraint. In this table, we denote parameters by using italics.

| Name                            | Constraint Description                                                                                                 | Score Name              |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Team Size Constraints            | Ensure project team sizes are within _minTeamSize_ and _maxTeamSize_. If the fields are left blank in the project.csv file, the program will look to the settings.csv file's _teamSize_ min and max fields to determine the project's team size.                                                   | weightMinTeamSize, weightMaxTeamSize          |
| Low GPA Constraint              | Ensure no more than _maxLowGPAStudents_ of students with _studentGPA_ < _lowGPAThreshold_ are on the same team               | weightMaxLowGPAStudents |
| ESL Student Constraint          | Ensure a group has no more than _maxESLStudents_ are on a team together                                                  | weightMaxESLStudents            |
| Student's Project Choice Constraint        | Ensure a student gets a higher preferred project choice, listed in _studentChoiceN_                                      | weightStudentChoice1       |
| Student First Choice Constraint | Optional constraint - Ensure a student with the _studentPriority_ flag gets the Project listed in their **'studentChoice1'** | weightStudentPriority   |
| Student Disallowance Constraint | Optional constraint - Ensure a student does not work with a disallowed student, listed in _studentAvoid_                | weightAvoid             |


- Accept data from the user other than that mentioned above in the above .csv files, though the program shall only consider the above data when producing a solution. This additional data shall not have a header name that matches any name already in use by the program.
  - The header label where the program or user lists the student assignment is **"assignment"**. If this field is not present in the students .csv, the program shall create it.
- Produce an output (.csv file) spreadsheet with the group assignment.
  - The software shall produce an output (.csv file) identical to the input, only with the additions of the group assignments for each student.
  - The software shall provide the score of such solution to the user.
- Warn if no valid solution exists.
  - The software shall alert the user if the inputs or settings do not allow it to output a solution that assigns all students to a group.
- Warn and/or stop execution if input data is missing or insufficient.
  - The software shall alert the user if data in the input .csv files is missing, possesses the wrong data format, or has an invalid value. For severe data errors or critical missing data, such that the program would not produce a reliable or useful result, the program shall also terminate.
    - Example: The program shall warn the user if the input is missing a max runtime. 
    - Example: The program shall warn and terminate if the input is missing a unique student identification number.
    - Example: The program shall warn and terminate if any student identification numbers are not unique.
- The program shall assign rewards based on parameters in the settings.csv file. This file shall come with default rewards established through testing. The program shall respect user modification to these values.

- Operate in two modes: 'Assignment' mode and 'Scoring mode'
  - In 'Assignment' mode, the program shall assign students to projects, as previously described.
  - In 'Scoring' mode, the program shall score an assignment provided by the user, using the same mechanisms that the program uses to score its own solutions. This mode shall also require the **"assignment"** field in the students.csv file.



_Should:_

- Develop the program in either C or Python.
- Break early if there is no improvement in score after some known time.

_May:_

- Have GUI for user interaction.
- Implement multiple algorithms.
