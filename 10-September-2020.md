# Weekly Meeting 9/10

In Attendance: Zoë DeFreitas, Jaeyoon Lee, David Yakovlev

Late: Bliss Brass

- Gantt chart was discussed and updated
- Students Handler code was re-reviewed as a team
  - A few changes need to be made to integrate it with the most recent version of settingsHandler and projectsHandler

### Team Size Scoring

- The new team size scoring function was reviewed as a team
  - A change was made to the code so that the bonus for max team size will not be awarded unless the min team size constraint is met
    - g. minTeamSize = 4, maxTeamSize = 5, if teamSize == 3 no bonuses will be awarded, but if teamSize == 6 minTeamSize Bonus will be awarded and if teamSize == 4 both bonuses will be awarded

### Assign Mode Test Case Error Exploration

- Zoë ran assignment mode on ALG-F001 using the parameters that were identified to work best during last week&#39;s exploration. The test case succeeded as long as the probability mutation was \&gt;0.1. However, no variations were found in the score while tweaking any other setting. Her assumption is that the case was too simple and not sensitive to the changes in other parameters.
- Zoë also intended to test what would happen when varying the mutation probability and using the real world test case.
  - She discovered that with a real world test case (~90 students and ~40 projects) the program took 10 minutes to complete 1% of the genetic algorithm execution. This was because the equation implemented to calculate the number of generations set the number of generations to ~72,000 at the default 20 effort
  - She ran 2 tests with 5,000 generations and found that, although both results created a higher score than the original assignments that Mark sent. The test run at 0.02 mutation probability was 3,000 points higher than the test run at 0.2 mutation probability.
- Assignment mode takes ~1.5 hours to complete 5,000 generations of a &quot;real world&quot; test case. This is too long to be able to find the best combination of settings for the genetic algorithm
- To investigate the problem Jae will run a test overnight with 50,000 generations to see what the convergence looks like. Based on those results the rest of the team will investigate more using the real world test case.
- Bliss found that while running smaller test cases (~12 students and ~5 projects) the score usually converged around 2,000 generations, perhaps the same pattern will be present with the real world test case
- Time may also be saved by optimizing the scoring module

### Action Items

- Bliss: Update settings csv test cases to reflect new documentation
- Jae: Run large real world test case
- Zoë: Make final changes to code
- David: test project/settings handlers
- Team: Final code merge on Saturday at 2pm

###