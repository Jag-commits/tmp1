

# How to Run

## Prerequisites

Required Libraries: Pygame

Commands:

`pip install pygame`

## Running Program

Ex) `python3 .\\main.py --ufClass PathCompression --rows 25 --cols 25 --components 1 --random 0`

View All Feature Descriptions: `python3 .\\main.py --h`

\*Note: adding verbose prints the individual unions between nodes

# Results

We implemented four UnionFind algorithms in Python (Quick Find, Quick Union, Path Compression, Union by Rank) and compared the efficiency of each operation across multiple input sizes:

We also created another implementation of quick find in Java and compared the efficiency differences between languages:

The results of these efficiency tests are shown in the graphs below:
<img width="2942" height="1975" alt="COMP359Project3\_SmallDataTest" src="https://github.com/user-attachments/assets/86ebd0c2-9753-4488-9002-7251c1dfd502" />
<img width="2484" height="1943" alt="COMP359Project3\_MediumDataTest" src="https://github.com/user-attachments/assets/2d8329ac-6863-487a-97bf-926dde54513e" />
<img width="2516" height="1938" alt="COMP359Project3\_LargeDataTest" src="https://github.com/user-attachments/assets/09968e8b-378f-4d84-a7e0-8343301706ac" />
<img width="2461" height="1934" alt="COMP359Project3\_ChainedDataTest" src="https://github.com/user-attachments/assets/125bbc37-3a64-42a9-bc50-2508149480e7" />

As we would expect the more complex impementations of Path Compression and Union By Rank are vastly more efficient when it comes to both the Union and find operations when compared to the simpler Quick Union and Quick Find implementations. Although the simpler implementations are comparable when it comes to their specified operation as a whole they are not as practical as the others. This speed by Path Compression and Union By Rank comes from the work they do to reorder the trees into more manageable systems. These reordered trees are far easier to union and faster to locate nodes than leaving the trees as they began. As shown in the graphs when the amount of inputs in the trees is increased the gap of the simpler to more complex implementations only grow.

Using the UnionFind implementation, we created a random maze algorithm, visualized with PyGame, which generates a unique maze at runtime. When generated with one component, all spaces in the maze are part of one subset, and there is a path between any two grid cells.

To solve the generated maze, an A\* search algorithm was implemented, and its solution is displayed over the generated maze

## Analysis Framework

The time complexity for each of the Union Find implementations are the following:

* Quick Union: Find O(N), Union O(N)
* Quick Find: Find O(1), Union O(N)
* Union by Rank: O(log N)
* Path Compression: Average Time taken/Amortized O(a(N)), where a = Inverse Ackermann Function

The theoretical expectations aligned with our results. Path Compression and Union by Rank performed substantially better with both Union and Find operations, especially with larger input sizes.

## Random Statistical Variables

Random Statistical Variables are used to influence the probability of opening particular walls between nodes when generating the maze.

Walls are defined as the following: North = 0, South = 1, East = 2, West = 3.

#### 0\) Standard:

$X = \\{0, 1, 2 ,3\\}$

|x|0|1|2|3|
|-|-|-|-|-|
|P(X=x)|0.25|0.25|0.25|0.25|

#### 1\) Vertical Corridors:

$X = \\{0, 1, 2 ,3\\}$

|x|0|1|2|3|
|-|-|-|-|-|
|P(X=x)|0.375||||

#### 2\) Horizontal Corridors:

$X = \\{0, 1, 2 ,3\\}$

|x|0|1|2|3|
|-|-|-|-|-|
|P(X=x)|0.125||||

#### 3\) Circular (Closest Wall to Center):

This method does not set static probabilities to certain directions.

$$
X = \\{W\_1, W\_2, W\_3, W\_4\\}
$$

$$P(X = W\_i) =
\\begin{cases}
0.85 \& \\text{if } W\_i = \\text{ Closest Wall } \\
0.05 \& \\text{otherwise }
\\end{cases} $$







# Bibliography

* Potato Coders. (2020, December 3). Union Find in 5 minutes — Data Structures \& Algorithms. YouTube. https://www.youtube.com/watch?v=ayW5B2W9hfo
* Sedgewick, R., \& Wayne,K.(2011).Algorithms,Fourth Edition. Addison-Wesley Professional
* WilliamFiset. (2017, April 7). Union Find Path Compression. Youtube https://www.youtube.com/watch?v=VHRhJWacxis
* LaTeX/Mathematics. (2026, March 21). Wikibooks. https://en.wikibooks.org/wiki/LaTeX/Mathematics
* **Pygame**
* take U forward. (2022, October 22). Disjoint Set | Union by Rank | Union by Size | Path Compression. YouTube. https://youtu.be/aBxjDBC4M1U?si=iwJjPUffQIsgTJ7L

