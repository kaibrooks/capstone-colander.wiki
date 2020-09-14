# Weekly Meeting 9/7

In Attendance: Mark Faust, Bliss Brass, Zoë DeFreitas, Jaeyoon Lee, David Yakovlev, Kai Brooks

### Assignment Mode Tests

- Jae ran the real world test case while varying the weights for studentChoice and team sizes after visually inspecting the results he found that a weight of 210 for studentChoice and 90 for both minTeamSize and maxTeamSize created the best visual solution
  - However, this result was still ~2,000 points worse than the solution that Faust provided
- Going forward we will test varying the weights to find which results in the best subjective solution
  - minTeamSize 3, weight 1000
  - maxTeamSize 4, weight 90
  - studentChoice weight 210
- We are pivoting from investigating the genetic algorithm setting to investigate the weights of scores looking for solutions that make sense instead of the solutions that have the best score

### Action Items

- Jae &amp; Zoë: run the real world test case with adjusted weights and send results to Faust
- David: update the requirements document to reflect the command line argument changes