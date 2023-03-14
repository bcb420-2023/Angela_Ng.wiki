## Objective
* Take the normalized data and rank the genes according to differential expression
* Perform threshold over-representation analysis to highlight dominant themes in the top set of genes
## Duration
* Estimated time: 
* Actual time: 
## Procedure
### Differential Gene Expression
1. Include an introduction with a brief summary of what was done in assignment 1 i.e. how the data got to this state for assignment 2.
2. Redo the density plots of the normalized and filtered data and include it in the Appendix.
3. Revisit MDS plot from Assignment 1 to decide what factors to include in model.
4. Create model to be used in calculation of differential expression.
5. Apply empirical Bayes to compute differential expression for the model.  Use Benjamni - hochberg for multiple hypothesis correction.
6. Visualize number of differentially expressed genes with Volcano plot.
7. Visualize top hits with heatmap.  
### Over Representation Analysis (ORA)
1. Divide the genes into statistically significantly up-regulated and down-regulated.
2. Find out the version of annotation data G:Profiler is using.
3. Run the query on all significantly differentiated genes, up-regulated, and down-regulated.  The parameters used in this query were
* Sources: GO biological process, KEGG, Reactome, and WikiPathways
* User threshold: 0.05
* Correction method: fdr
* GO electronic annotations: excluded
4. Visualize the Manhattan plots.
5. Answer interpretation questions including looking for publications that would support some of the results seen.
## Results

## Conclusion and Outlook
## Issues Encountered
* When trying to use `Biobase::ExpressionSet` the assay data cannot have duplicates.  Originally, in assignment 1 I found there were 6 genes with duplicates and kept them in.  I have decided to remove them from the dataset at this point partly due to this error and the fact that the duplicated genes are each duplicated once so in total each has two counts.  This does not seem like a significant amount of duplication and it seems like it might be due to an error in measurement for example.
* It was difficult making the column labels readable for the complex heatmap.  This was solved by changing the font size by adding the argument `column_names_gp = gpar(fontsize = 7)`.  Complex heatmap's other settings such as the width of each column can be changed too, for example `width = ncol(heatmapMatrix)*unit(2, "mm")`.
## Extra notes
* About half of the genes were differentially expressed both before and after correction.  This is quite surprising to me and makes me think the authors have potentially done some filtering of the data as their data analysis procedure is not well documented.
* In G:Profiler's R package `gprofiler2` they do not have Benjamni - hochberg as an option for the correction method, so instead I opted to use FDR.
## References
