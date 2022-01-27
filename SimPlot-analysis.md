# Methodology
A SimPlot analysis uses a window of a specified size and a specified advancement step to slide this window over the Multiple Sequences Alignment (MSA). Every sub-MSA covered by the window is extracted and a distance matrix based on a selected distance model is generated. This distance matrix is then used to produce a similarity plot for every consensus sequence against the reference sequence chosen by the user. The variations in similarity between the reference sequence and the consensus sequences can be used, for example, to detect potential recombination events.

## Main features
- 43 DNA distance and 20 amino acid distance models are available (including models from [Biopython](https://biopython.org/) and [Cogent3](https://cogent3.org/))
- Multiprocessing functionality is available
- MatPlotlib-based plots with a toolbar to easily customize and save the outputs in multiple formats
- Plots can be viewed in a pop-up window (with the toolbar)
- A new quality control window will open an interactive HTML page to access additional information with the distance calculability diagnostic

## Settings
**Window length**: Determines the size of the sliding window 

**Step**: Determines the size of the advancement step of the sliding window (with overlap)

**Strip gap**: Determines the maximum number of ambiguous positions allowed in a consensus sequence (optional)

**Multiprocessing**: Allows multiple windows to be analyzed simultaneously. Recommended for large datasets

**Distance Model**: 43 DNA models and 20 amino acid models available

### Simplot analysis example

![Simplot analysis](https://github.com/Stephane-S/Simplot_PlusPlus/blob/master/Docs/images/simplot_gif.gif)

# Quality control tool
A new feature of SimPlot++ is the quality control feature for the Simplot analysis allowing the user to visualize gap-related data (such as the regions where the number of gaps in the consensus sequence was higher than the gap threshold permitted). 

Overall data completeness (whether genetic distances were successfully computed or not in each window) can also be viewed through this feature.

Since certain models can generate errors when computing genetically distant sequences (divisions by zero, log of negative numbers, etc.), it is recommended to use this feature to check if such issues happened. If it did, it is recommended to modify the analysis parameters, consensus groups, consensus threshold, or the distance model used. As a general rule, simpler models tend to be more lenient. 
