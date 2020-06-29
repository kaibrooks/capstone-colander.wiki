### Constraint
A desired output for the program. The program will attempt to satisfy as many of the constraints as possible.

_Example: Assign a student their first project preference_

_Example of a binary constraint: Did a student get their first choice?_

### Parameter
A user-adjustable setting which dictates the values by which the algorithm considers a constraint met. Binary constraints do not have parameters, as they either pass or fail outright. The program will not run if the user does not supply the necessary parameters.
Example: Minimum and maximum students per team.

### Weight
A user-adjustable reward for the algorithm accomplishing a given constraint. The program will NOT run without a provided set of weights if the user does not specify them. Higher weights correspond to the algorithm putting more emphasis on meeting those constraints.

_Example: If the algorithm assigns a student to their first choice, it receives a reward of 50 points._

_Example: If the algorithm assigns too many students to a group, it receives a penalty of 300 points._

### Solution
An output of the program: an assignment of students into groups. The algorithm runs through many solutions, scores them, and presents the highest-scoring solution to the user. A “valid solution” is one where each student has an assignment, irrespective of any other constraint.

### Assignment
The placement of a student into a project group, as determined by the program

### Score
A value assigned to a solution, as the sum of the rewards granted by meeting its individual constraints, minus the sum of the penalties granted by failing to meet constraints. A higher score corresponds to a “better” solution (ie, a solution which satisfies more constraints or constraints with more weight). Unless expressed otherwise, “score” refers to the highest score given to the generated solution. In the event multiple algorithms develop solutions, we shall list the score for each algorithm, in a directly-comparable manner. References to the “quality” or “goodness” of a solution refers to this score. References to a “reward” or “penalty” increases or decreases this score. 

### Option
A user-adjustable setting which does not alter the score of the program.

_Example: The user changes the name of the output file._
