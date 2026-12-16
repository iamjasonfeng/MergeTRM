# MergeTRM

MergeTRM: Merging of Parallel Reasoning
Trajectories in Recursive Neural Networks

[PDF](https://iamjasonfeng.github.io/MergeTRM/MergeTRM.pdf)

Abstract

I introduce Merging Loops, a method for progressively combining parallel reasoning trajectories in
recursive neural networks. I implement the method in MergeTRM, a Sudoku solver that begins with
four streams working on different spatial arrangements of the same puzzle. The model aligns and merges
their answer and reasoning states in pairs. The two resulting streams continue solving the puzzle in new
arrangements before merging into a single stream for final refinement. On 5,000 Sudoku-Extreme test
puzzles, MergeTRM achieved 18.035% mean exact accuracy across four evaluations, compared with
13.90% for a serial control. This represents a gain of 4.135 percentage points, or 29.75% relative to the
control. Both models applied the shared network 192 times per puzzle, but MergeTRM used eight
sequential segments instead of sixteen.
