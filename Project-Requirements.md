### Capstone Colander Requirements

***

### Shall:
* Assign all students to capstone projects
* Accept .csv file(s) as input with at least the following delimiters:
    * A unique Student Identifier
    *  That student's project preferences
    * That student’s list of other students they cannot be paired with
    * Non-native English speaker flag
    * Project 1st choice “priority” flag
    * Project Information
* Produce an output (.csv or similar) within 1 hour of run time
* Warn if only an invalid solution exists
* Output some measurable “accuracy” or “score” for the assignment
* Possess a “default” set of parameters that are used when not provided by the user

***

### Should:
* Have the following weight vectors:
    * Student project preference
    * GPA mixing (eg, group GPA)
    * Number of students per project (score)
    * Non-english speakers (ESL)
* Have the following user-adjustable parameters:
    * The above weight vectors
    * “Time cutoff” for running
    * Desired number of students assigned to a project (target)
    * The number of students assigned to a project with a user-defined GPA range
    * The number of English as a second language students assigned to a project 
* Break early if there is no gain in performance after some condition
* Increase a students second choice priority if they do not get their first
* Be containerized (eg, Docker)

***

### May:
* Violate constraints if absolutely necessary to create a valid solution (eg, multiple non-english speakers)
* Have GUI for user interaction
* Implement multiple algorithms
