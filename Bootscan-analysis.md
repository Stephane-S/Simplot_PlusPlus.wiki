# Methodology
Bootscanning is a pipeline consisting of 4 steps, all done over a sliding window (just like the SimPlot analysis).
## Steps
1. The subsequences extracted from the consensus groups are bootstrapped N amount of time.
2. For each of the N bootstrapped Multiple Sequences Alignments (MSA), a distance matrix is generated.
3. A phylogenetic tree is generated for each distance matrix (Neighbor-Joining or UPGMA).
4. The conflicting phylogenetic signals are quantified and expressed as the % of trees where each sequence is the nearest neighbor of the reference sequence. 

## main features
- 43 DNA models are available for generating the distance matrices
- A multiprocessing feature
- Matplotlib-based plots with a toolbar to easily customize and save the outputs in multiple formats.
- Plots can be viewed in a pop-up window (with the toolbar)

## Settings
**Bootstrap**: Amounts of replications to generate for each dataset (window)

**Tree model**: Neighbor-Joining or UPGMA

**Window length**: Determines the size of the sliding window 

**Step**: Determines how much the window will slide very iteration (with overlap)

**Distance Model**: 43 DNA models available

**Multiprocessing**: Allows multiple windows to be analyzed simultaneously. Recommended for big data sets.

