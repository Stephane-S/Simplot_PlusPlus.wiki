# Methodology
A SimPlot analysis employs a window of a specified size and step to slide over the Multiple Sequences Alignment (MSA). Every subsequence covered by the window is extracted and a distance matrix based on a specified model is generated. These distance matrices are then used to plot the similarity of every sequence in the MSA against a specific sequence chosen by the user. The variations in similarity between the reference and the other sequences can help detect potential recombination events.

## Main features
- 43 DNA distance and 20 amino acids models models are available (includes models from [Biopython](https://biopython.org/) and [Cogent3](https://cogent3.org/)).
- A multiprocessing feature
- Matplotlib-based plots with a toolbar to easily customize and save the outputs in multiple formats.
- Plots can be viewed in a pop-up window (with the toolbar)
- A new quality control window will open an interactive HTML page to access additional information on the output quality.

## Settings
**Window length**: Determines the size of the sliding window 

**Step**: Determines how much the window will slide every iteration (with overlap)

**Strip gap**: Determines the maximum amount of ambiguous positions allowed in a consensus sequence to be included (optional)

**Multiprocessing**: Allows multiple windows to be analyzed simultaneously. Recommended for big data sets.

**Distance Model**: 43 DNA models and 20 protein models available

### Simplot analysis example

![Simplot analysis](https://github.com/Stephane-S/Simplot_PlusPlus/blob/master/Docs/images/simplot_gif.gif)

# Quality control tool
A new feature of SimPlot++ is the quality control feature for the Simplot analysis where the user can view gap-related data (such as the regions where the amount of gaps in the consensus sequence was higher than the gap threshold permitted). 

Overall data completeness (whether genetic distances were successfully computed or not in each window) can also be viewed through this feature.

Since certain models can throw errors when computing genetically distant sequences (divisions by zero, log of negative numbers, etc.), it is recommended to use this feature to check if such issues happened. If it did, it is recommended to modify the analysis parameters, consensus groups, consensus threshold, or the distance model used depending on the analysis. As a general rule, simpler models tend to be more lenient. 
