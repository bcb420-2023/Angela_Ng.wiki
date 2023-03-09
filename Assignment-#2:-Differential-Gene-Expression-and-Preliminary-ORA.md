## Objective
* Take the normalized data and rank the genes according to differential expression
* Perform threshold over-representation analysis to highlight dominant themes in the top set of genes
## Duration
* Estimated time: 
* Actual time: 
## Procedure
1. Include an introduction with a brief summary of what was done in assignment 1 i.e. how the data got to this state for assignment 2.
## Results

## Conclusion and Outlook
## Issues Encountered
* When trying to use `Biobase::ExpressionSet` the assay data cannot have duplicates.  Originally, in assignment 1 I found there were 6 genes with duplicates and kept them in.  I have decided to remove them from the dataset at this point partly due to this error and the fact that the duplicated genes are each duplicated once so in total each has two counts.  This does not seem like a significant amount of duplication and it seems like it might be due to an error in measurement for example.
## Extra notes
* About half of the genes were differentially expressed both before and after correction.  This is quite surprising to me and makes me think the authors have potentially done some filtering of the data as their data analysis procedure is not well documented.

## References
