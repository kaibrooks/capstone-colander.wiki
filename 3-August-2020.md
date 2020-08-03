# Weekly Meeting 8/3

In Attendance: Mark Faust, Bliss Brass, Kai Brooks, Zoë DeFreitas, Jaeyoon Lee David Yakovlev

### Code Review:

- Is the datetime library really necessary? Does the library include the today() function? Both of these questions need to be investigated
- Libraries should be grouped by whether they are written by the team or from an outside source maybe even indicate origin in comments
- All warnings, errors and status messages should uniform this can be creating functions to output status messages
- No error should occur when overwriting an output file just throw a warning message instead of terminating (line 55)
- py should call an &quot;assignment&quot; function instead of a &quot;genetic algorithm&quot; function
- The code should check each input csv file exists and is in the proper format and send appropriate error messages to the console before exiting
  - This can be done with a boolean flag and an if statement

### Meeting:

- Project schedule only needs to reference the functionality of test cases (e.g. test cases for the command line parser) and not the individual test case names (e.g. command line parser test 3)
  - The same can be said for the WPRs, unless you have only finished some of the test cases for your assigned task then you can reference which have been completed in your WPR
- Gantt Chart should be continuously updated to reflect the completion dates of tasks
- For revisions to specifications document and requirements document send out an email to everyone with the proposed changes for approval.