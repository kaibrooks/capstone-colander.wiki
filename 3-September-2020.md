# Weekly Meeting 9/3

In Attendance: Bliss Brass, Zoë DeFreitas, Jaeyoon Lee, David Yakovlev

- Gantt chart was discussed and updated

### Assign Mode Test Case Error

- David discovered while running ALG-F002 (low gpa threshold test) that the genetic algorithm is not producing the expected solution as listed in the test case description. Two problems were identified.
  - The solution listed in the test case description is incorrect. This was changed.
  - The genetic algorithm would consistently assign students to projects not listed in their choices and the group sizes were too small.
    - To fix this we tried to increase the weight of the groupSize constraint to see if that would fix the problem. It did not consistently create ideal results. In fact, the score varied greatly between runs.
- Based on the investigation of ALG-F002 we decided to try running ALG-F001 which is a more straightforward test case. While running that test we expected the genetic algorithm to assign each student their first choice project. However, this did not happen and once again the scores for the resulting solutions varied wildly.
  - We explored different amounts of effort for the genetic algorithm, and even different numbers of generations. However, no differences were found in those variation
- Further investigation of the genetic algorithm settings are required to identify if this problem is fixable.
  - Each person was assigned 1-2 variables to investigate by running ALG-F001 while varying different settings to find better running conditions.

### Action Items

- Genetic algorithm settings investigation
  - Jae: population size, mutation probability, number of generations (long)
  - David: Elite ratio
  - Bliss: crossover probability
  - Zoë: crossover type, parents portion

###