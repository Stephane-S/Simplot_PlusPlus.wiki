Statistical tests for the detection of recombination events from the PhiPack package by Trevor Bruen have been implemented in SimPlot++. This implementation includes a graphical interface in order to simplify it's usage. The multiprocessing option is recommended for faster results. 

 The Phi , Phi profile, Max χ2 and NSS tests are available for both the ungrouped (raw sequences) and grouped consensus sequences. 

Additional information on these tests can be found [here](https://www.researchgate.net/publication/229005330_PhiPack_PHI_test_and_other_tests_of_recombination).



Additionally, a new proportion test has been designed as a complement to the traditional SimPlot analysis in order to identify the most likely mosaic regions in the grouped sequences. It is an indirect test based on the proportion of genetic distances extracted from the SimPlot distance matrices. The score is an indicator of the signal strength but should not be taken as a recombination signal. It's purpose is to help guide the user and highlight the most promising leads.

### Example Output
![recombination](https://github.com/Stephane-S/Simplot_PlusPlus/blob/master/Docs/images/recomb_gif.gif)
