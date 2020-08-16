# Overview
1. Genetic Algorithm Background  
    1.1. The steps to a genetic algorithm  
    1.2. Genetic Algorithm Terminology  
    1.3. Specific Implementation

2. Pseudo-Coded and Solution Analysis  
    2.1. State Space Complexity  
    2.2. Scoring a Solution  
    2.3. Loading and Writing a CSV  
    2.4. Git Methodology  
    2.5. Unit Testing  
    2.6. Integration Testing  
    2.7. Requirements.txt  
    2.8. Makefile

# 1. Genetic Algorithm Background

A genetic algorithm is a type of algorithm that morphs its strategy over time to seek an optimal solution. It&#39;s called a genetic algorithm because it emulates the way organisms in nature recombine DNA during breeding, resulting in offspring better fit for their environment. As in life, genetic algorithms recombine their solution strategies, with the better members &#39;DNA&#39; carrying forward to future generations. Optimally, each generation performs slightly better than the previous, and over thousands of generations, the algorithm converges on a solution.

Genetic algorithms work in these stages:

1. Attempt a solution to a problem and receive a score for that solution (also called &#39;fitness&#39;)
2. Select the best performing members to become parents
3. Breed a new generation
4. Repeat until some set limit (generations, time, etc.)

We will explore each of those stages in detail, but first, it&#39;s essential to know what the algorithm produces. Let&#39;s look at how this works in biology, then link it back to computer science. I&#39;m going to make some gross simplifications here, so Biologists may want to avert their oculus uterque:
- In nature, we have a population of animals
- Each population has many members — many individual animals)
- Each animal has a chromosome (DNA), which determines its features.

Axioms:
- Animals with &#39;better&#39; DNA succeed in life more than ones with &#39;worse&#39; DNA
- The animals with the &#39;better&#39; DNA breed a new generation of members with &#39;better&#39; DNA
- Over time, the population&#39;s DNA improves, and the animals succeed more each generation

Likewise, for genetic algorithms:

A genetic algorithm starts with a population of members, each one just being a single solution (encoded as a chromosome) to a problem. Each member attempts a solution and receives a score. The highest-scoring members &#39;breed&#39; a new population by recombining and multiplying their solutions. Over time, the algorithm improves.

A chromosome is just an array with some arbitrary data in it. Generally, we use numbers or binary, and we use some system to &#39;decode&#39; the output from the algorithm into a useful solution. Genetic algorithms produce strings of data and receive a score. Higher scores cause the algorithm to produce strings more like those; lower scores cause the algorithm to produce strings less like those. It&#39;s up to the developers to create an encoding scheme and a scoring mechanism that makes sense for the specific program.

Big note: Genetic algorithms do not &#39;care,&#39; nor do they &#39;know&#39; what problem they&#39;re solving. The algorithms produce many different chromosomes, receive a score for each one, and then make more chromosomes that are more or less like the last ones.

Let&#39;s take a look at an individual member&#39;s chromosome (or as we call it in this project, a solution). For this project, we&#39;re telling the algorithm to produce chromosomes consisting of integers. Let&#39;s look at an example of one:

[1 7 6 7 3 11 2 7 3 2 2 1…]

This output isn&#39;t much use to us, (i.e., &quot;what does it mean?&quot;). We need to develop an encoding scheme to turn that chromosome into a solution we can use.

For our encoding scheme, let&#39;s assume that each value represents a project number, and each entry represents a student (listed in some arbitrary order). So, we would decode the above chromosome like so:

| Student 1&#39;s Assignment | Student 2&#39;s Assignment | Student 3&#39;s Assignment | Student 4&#39;s Assignment | Student 5&#39;s Assignment | …Student N&#39;s Assignment |
| --- | --- | --- | --- | --- | --- |
| 1 | 7 | 6 | 7 | 11 | … |

In this example, the &#39;solution&#39; this chromosome proposed was:
- Assign Student 1 to Project 1
- Assign Student 2 to Project 7
- Assign Student 3 to Project 6
- Assign Student 4 to Project 7
- Assign Student 5 to Project 3
- …and so on

Let&#39;s emphasize the fact that this is an arbitrary encoding method. We could easily use a different approach or a different data type. For instance, if we used binary instead of decimal, we would encode each &#39;student&#39; as a 4-bit representation).

The encoding method is just so we, the developers, can make sense of the type of data a genetic algorithm outputs, and apply it in a useful way.

A chromosome is an output from the genetic algorithm. We often use the term chromosome and solution interchangeably, though, on a more technical level, a chromosome is an output, a solution is an interpretation of a chromosome into a useful result (in this case, project assignments).

## 1.1. The steps to a genetic algorithm

#### 1) Attempt a solution to a problem and receive a score

The first step in each generation is to have each member attempt their solution and receive a score. Each member has a chromosome. So the chromosomes might look like this (we truncate this example, the chromosome would have a length equal to the number of students):

| Chromosome | Student 1&#39;s Assignment | Student 2&#39;s Assignment | Student 3&#39;s Assignment | Student 4&#39;s Assignment | Student 5&#39;s Assignment |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 7 | 6 | 7 | 11 |
| 2 | 2 | 3 | 6 | 1 | 4 |
| 3 | 3 | 11 | 4 | 7 | 4 |

To receive a score, we devise some scoring method to reward the algorithm for following certain constraints. Again, to reiterate, the algorithm does not know or understand these constraints or scoring mechanisms; it gets a score and does more or less of something.

In our case, we want to reward the algorithm for giving students their first picks (among other things, but let&#39;s stick with this for now). Let&#39;s say these were the following students&#39; choices:

| Student | Choice 1 | Choice 2 | Choice 3 | Choice 4 | Choice 5 |
| --- | --- | --- | --- | --- | --- |
| Student 1 | 3 | 1 | 4 | 11 | 2 |
| Student 2 | 7 | 3 | 9 | 2 | 5 |
| Student 3 | 6 | 4 | 11 | 2 | 1 |

Chromosome 1 assigned (from the previous table):
- Student 1 to Project 1
- Student 2 to Project 7
- Student 3 to Project 6

Let&#39;s assume a reward of 100 points for Choice 1, 80 for Choice 2, 60 for Choice 3, etc. Here are the scores for the first three students of Chromosome 1:
- Project 1 is Student 1&#39;s second choice: 80 points
- Project 7 is Student 2&#39;s first choice: 100 points
- Project 6 is Student 3&#39;s first choice: 100 points
- Total: 280 points

Using this same method, we calculate that
- Chromosome 1 receives (80 + 100 + 100) = 280 points
- Chromosome 2 receives (20 + 80 + 80) = 180 points
- Chromosome 3 receives (100 + 60 + 80) = 240 points

In reality, each chromosome would have a placement for each student. A population has 100 or more chromosomes, so we write some scoring function to perform this calculation for us, and return that value to the algorithm.

#### 2) Select the best scoring members to become parents

Once each chromosome receives a score, the algorithm selects the best members to recombine their chromosomes and create a new generation. This selection is usually some percentage of the total population, such as the top half or third.

In the above example, we can see that Chromosome 1 and 3 were the best performers, and 2 was the worst. Again, in reality, we would have 100 or more of these chromosomes, each with a score. Also, we would select members to become parents with a more probability-based method, known as Roulette Selection.

For the members that didn&#39;t get selected, it&#39;s the end of the road for them. That solution doesn&#39;t continue to the next generation, effectively wiping it out of the population. Better luck next time.

#### 3) Breed a new generation

Now that we have the highest scoring members, it&#39;s time to recombine them to form a new generation. To visualize this, let&#39;s take Chromosome 1 and 3 from the above and recombine them.

Genetic algorithms employ a few different methods to combine chromosomes, but for this example, let&#39;s use a &#39;one-point method.&#39; In this method, the chromosomes split at a random point, and recombine together, half of one, half of the other. Here&#39;s an example, breaking after the first data point:

| Parent Chromosome | Data Point 1 | Data Point 2 | Data Point 3 | Data Point 3 | Data Point 4 |
|-------------------|--------------|--------------|--------------|--------------|--------------|
| 1                 | 1            | 7            | 6            | 7            | 11           |
| 3                 | 3            | 11           | 4            | 7            | 4            |
| New               | 3            | 11           | 4            | 7            | 4            |

Decoding this example, the &#39;solution&#39; the new chromosome proposes is:
- Assign Student 1 to Project 1
- Assign Student 2 to Project 7
- Assign Student 3 to Project 4
- Assign Student 4 to Project 7
- Assign Student 5 to Project 4

Scoring this new example gives us
- Project 3 is Student 1&#39;s first choice: 100 points
- Project 7 is Student 2&#39;s first choice: 100 points
- Project 6 is Student 3&#39;s first choice: 100 points
- Total: 300 points

In this entirely coincidental and not-at-all planned example, this new member has a much better score than the previous members. Parents recombine chromosomes this way, repeatedly until the population reaches the original points again (that is, if the population started with 100 members, it will always &#39;breed back up&#39; to that number).

Note on scoring: In addition to individual scores, we also compute group-based scores to ensure we have appropriate group sizes. For these calculations, we use a second scoring round that applies a reward or penalty to the chromosome&#39;s score. For instance, we might read the entire chromosome, and note how many times a specific number appears (i.e., how many times a chromosome put somebody into a given group). If it&#39;s outside some parameter, we apply a penalty to the score.

#### 4) Repeat

The genetic algorithm repeats this process until some predefined stopping point (number of generations, time, score, etc.).

In the end, we present the best chromosome of the best member of the last generation as our final calculated solution.

Because selection and breeding are somewhat random, it&#39;s entirely possible (and expected) that many new members won&#39;t improve on the previous generation. That&#39;s okay because we have a large population and repeat the scoring, selection, and breeding process thousands of times. Not all members turn out to have useful chromosomes, but those with useful chromosomes get selected and slowly inch the overall population toward better and better solutions. As in nature, evolution doesn&#39;t happen with drastic changes from generation to generation; it involves tiny improvements over hundreds or thousands of generations that result in considerable improvements over time.

## 1.2 Genetic Algorithm Terminology
#### Breeding
The process by which Parents in a population create new members to 'refill' the population after Selection.

During the breeding process, the algorithm selects some number of Parents, and then mixes their Genes with other parents to create new Chromosomes. Parents repeat this process until the population reaches its original size.

#### Chromosome
A single solution to a problem, represented as a data array. 

Chromosomes can exist as arrays of binary, integers, floating-point numbers, or other data types. This project uses integer chromosomes (i.e., arrays containing integers).

Chromosomes 'create' a solution by the developers implementing some scheme to make sense of the data they contain. In this project, we 'encode' data such that each gene in the chromosome represents a single student's group assignment. Other developers may use different 'encoding' methods for the same problem.

Generally, we look for methods that use the smallest chromosome length.

#### Crossover
The method by which two Parents produce a new chromosome. 

Many crossover methods exist, such as picking a point on both parents and taking the left portion of one and the right portion of the other ('one-point' crossover), or having a random probability of each gene being from either parent ('uniform' crossover). 

#### Fitness
The score a chromosome receives, with higher fitness representing a 'higher quality' solution.

The developers create a method of scoring the chromosome by reading and interpreting its data. 

Chromosomes with higher fitness scores have a greater probability of being selected as parents, which results in a better overall solution over time.

#### Gene
An individual data point in a chromosome.

#### Generation
The creation of chromosomes and evaluating them for each member of the population.

In each generation, new members enter the population through breeding. All members attempt to solve the problem and receive fitness evaluations.

#### Elite
A high-fitness member of which the algorithm advances to the next generation untouched. Sometimes called "Elite Selection."

When using Elite Selection, the algorithm takes a number of the highest-fitness members in each generation and advances them to the next generation as-is, skipping the breeding and mutation process for these members.

This method has the advantage of increasing the overall fitness per generation and generally raising the rate of improvement. However, too many elites may cause the population to have less diversity, resulting in less exploration of the total solution space. It can also cause the algorithm to get stuck at local maxima and creates over-reliance on mutations to overcome plateaus.

#### Member
A single chromosome.

Member is sometimes used to represent an individual in a population, as it aids in understanding when compared to evolution through natural selection.

#### Mutation
A randomized change in a chromosome.

Mutations typically change a single gene by randomizing it. The mutation rate determines the probability of a mutation occurring.

Other mutation types exist, such as randomizing every gene in the chromosome, shuffling (rearranging) the chromosome, or swapping the places of two genes in a chromosome. Mutation type is generally a problem-specific consideration.

Most mutations result in a lower-fitness solution, so a large mutation rate lowers the overall fitness in a population.

However, having some mutation rate benefits the algorithm. It offers diversity to the solution space and allows the algorithm to explore solutions that do not otherwise exist in the population, which may result in improvement. Mutations are also the principal way algorithms overcome long Plateaus.

#### Parent
A Chromosome Selected for Breeding.

In each generation, the members the algorithm selected through the Selection process become Parents.

Parents generally 'pair up' and create a new Chromosome through the Breeding process. Parents may breed multiple times, creating numerous different chromosomes, depending on the parent ratio the algorithm uses.

The chromosomes of the 'offspring' have similar data configurations as their Parents; thus, the solutions of a population tend to converge over time.

#### Plateau
A point where the algorithm does not make significant improvements over a substantial time. Named so because plotting the solution looks like a plateau of little to no increase over a long period.

Generally, plateaus indicate the algorithm is either stuck at local maxima, or has found the best possible solution in the space (the global maximum). The primary method the algorithm uses to overcome plateaus is Mutation.

Plateaus occur when no combinations of chromosomes in an entire population improve upon the current overall fitness (or, the chance of the necessary chromosome occurring is exceptionally improbable).

Given enough time, all genetic algorithms will plateau, generally at the global maxima. However, there is no consistent way to determine if a plateau occurs at local or global maxima.

#### Population
A collection of chromosomes.

Developers set a population size, and the algorithm does not deviate from this size between generations. Parents always create new members up to the population size. 

Larger populations represent more attempts at a solution and can create more diversity in the chromosomes, but take longer to run.

#### Selection
The process by which the algorithm determines which chromosomes becomes Parents during Breeding.

The selection process evaluates each member of a population's fitness and selects some portion of them to become parents. This process generally uses a 'roulette wheel selection,' which results in chromosomes with higher fitness scores having a greater probability of the algorithm selecting them. 

Roulette Wheel Selection is named so because it has the same probability as creating a pie chart with each member having an edge length equal to its fitness, then 'spinning the wheel' and selecting a member at a random point.

Roulette Wheel Selection has the advantage of generally taking the best members, but also randomly selecting a handful of 'less-fit' members that may increase the solution's score when they breed.

Other semi-random selection methods exist, such as Tournament Selection (group members at random and select the ones with the highest fitness from each group).

#### Solution
A chromosome. 

Developers generally use the term 'solution' when referring to the outcome of a chromosome and 'chromosome' when referring to the data structure by itself.


## 1.3. Specific Implementation

The genetic algorithm has the following parameters:

#### max_num_iteration
The number of generations. The algorithm may stop before this if it reaches max_iteration_without_improv (below) first.

#### population_size
The population size. Each generation, the genetic algorithm creates this many members to attempt the problem.

#### mutation_probability
The mutation rate. The algorithm randomly scrambles this many members each generation.

#### elit_ratio
The portion of each generation to move on automatically as elites.

#### crossover_probability
The probability of crossover for each gene when using a 'uniform' crossover type

#### parents_portion
The portion of each generation selected as parents

#### crossover_type
The crossover type used during breeding: 'uniform', 'one_point', or 'two_point'

#### max_iteration_without_improv
The number of generations without improvement before stopping early (i.e., the number of generations of 'plateauing'). This parameter prevents the algorithm from wasting time if it's not improving, and gives the solution to the user more quickly. However, setting this number too low may cause the algorithm to stop on a local maxima, without sufficiently exploring the solution space. Setting this equal to 'max_num_iteration' disables its use.

# 2. Pseudo-Code and Solution Analysis

## 2.1 State Space Complexity

- Let n be the number of students
- Let m be the number of possible projects

The state space complexity for this problem is of a factorial nature, classified as NP-complete. As such, direct computation of a usefully-sized input is impossible (see footnote 1) in any practical amount of time. As such, we must create an algorithm that employs search heuristic methodology.

For the primary algorithm, we use a genetic algorithm. Our problem is of the class of combinatorial optimization problems, and we elect to use a genetic algorithm for its use in similar problems of this class and complexity.

## 2.2 Scoring a Solution

#### Equation for calculating an individual student score:

- LET num\_projects = the total number of possible projects
- LET p\_max = the number of points awarded for a &quot;first pick&quot;
- LET assignment\_choice = the assignment choice (eg, second choice, i = 2)
- individual\_score = p\_max - (p\_max / num\_projects)\*(assignment\_choice - 1)

Ex: 5 projects, 100 points, getting first pick:

= 100 - (100/5)\*(1-1)

= 100 - 0

= 100 points

Ex: 5 projects, 100 points, getting third pick:

= 100 - (100/5)\*(3-1)

= 100 - (20) \* 2

= 100 - 40

= 60 points

To find the total score for the solution, multiply by the number of students:

total\_score = individual\_score \* num\_students

## 2.3 Loading and Writing a CSV
We use [Pandas](https://pandas.pydata.org/) to handle CSV files, and this reduces loading, writing, and exporting to three commands:
```
READ\_CSV file.csv
UPDATE newdata
TO\_CSV newfile.csv
```

## 2.4 Git Methodology

We follow a master -> dev -> feature methodology.

Feature branches are untested, where code-in-progress exists. Developers shall commit new code to a feature branch and submit pull requests when moving code between branches.

The Dev branch is where code that passed testing exists.

The Master branch is where code that passed integration testing exists.

[![Git Workflow Diagram](https://github.com/kaibrooks/capstone-colander/blob/gantt/docs/wiki/specs/git.png)](https://raw.githubusercontent.com/kaibrooks/capstone-colander/gantt/docs/wiki/specs/git.png)
_Git Workflow Diagram_

## 2.5 Branch Testing Protocols

Code shall go through unit testing before merging to dev. Each Python script includes its own unit test, test\_[filename].py (with the exception of standard libraries). We reference these unit tests in test documentation. Before merging to dev, the associated branch shall pass all unit tests.

## 2.6 Integration Checks

Code shall go through integration checks before merging to master. The nature of these integration checks depend on which files exist in master at the time of the pull request and are may not be specifically listed. One other user must approve pull requests; that user is responsible for performing the integration check.

## 2.7 Requirements.txt

The file contains all the required libraries for this program, one per line. Various systems, such as the Docker read this file to create the development and running environment required. Developers shall add new libraries to it as needed throughout the project.

## 2.8 Makefile

This file shall download any required libraries listed in 'requirements.txt' above, though it will not reference that file directly at the request of the customer. It will instead contain the exact same libraries present in requirements.txt, with a series of installation commands through pip.

***

###### _[1](#sdfootnote1anc) Unproven, and beyond the scope of this project. Should someone prove this incorrect, this algorithm becomes effectively obsolete._