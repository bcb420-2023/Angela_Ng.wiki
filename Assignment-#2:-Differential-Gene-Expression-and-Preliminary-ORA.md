## Objective
* Take the normalized data and rank the genes according to differential expression
* Perform threshold over-representation analysis to highlight dominant themes in the top set of genes

## Duration
* Estimated time: 12 hours
* Actual time: 16 hours

## Procedure
### Differential Gene Expression
1. Include an introduction with a brief summary of what was done in Assignment 1 i.e. how the data got to this state for Assignment 2.
2. Redo the density plots of the normalized and filtered data and include it in the Appendix.
3. Revisit MDS plot from Assignment 1 to decide what factors to include in model.
4. Create model to be used in calculation of differential expression.
5. Apply empirical Bayes to compute differential expression for the model.  Use Benjamini-Hochberg for multiple hypothesis correction.
6. Visualize number of differentially expressed genes with volcano plot.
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
In this assignment, we found that 6179 out of 12381 genes that are significantly differentially expressed with a threshold of 0.05.  After applying Benjamini-Hochberg for p-value correction there were 5236 genes significantly differentially expressed using the same threshold of 0.05.  The heatmaps showed clustering within cohorts and NF samples cluster very nicely together and are distinct from DCM and ICM.  ICM also clusters with other ICM samples but to a lesser degree than NF.    It seems genes up-regulated in NF are down-regulated in ICM and DCM and vice versa.  The threshold over-representation analysis showed dominant themes in mitochondria, metabolic processes, and gene expression such as in transcription and translation.

The publication by (Rosenbaum, Agre, and Pereira 2020) supported the authors' findings in that for DCM differentially expressed genes are implicated in transcription and translation.  (Dang et al. 2020) also had similar findings that in ICM enriched pathways were found in mitochondria and gene expression such as in post-translational modification.  (Dang et al. 2020) also used (Sweet et al. 2018)'s findings from this data set to validate their own and found the results to be consistent.

## Conclusion and Outlook

It was interesting to see that almost half the genes were statistically significant both before and after p-value correction; this is much higher than I expected.  I was also able to get the same results as the authors for both the heatmap and results from ORA.  Considering, the authors did not provide much documentation for what normalization methods were performed on the data other than RPKM normalization this can be an indication that they did normalize and preprocess the data in other ways and the data is most likely processed rather extensively.

It is also reassuring to see that I am able to replicate results the authors got and others have validated their findings with the authors' data as well.  This is an indication of reproducibility which is sometimes a challenge in the field of bioinformatics.  However, I wish the methods used to process and analyze this data was better documented.

This leaves me optimistic for future assignments in being able to get good results from this data and or reproducing the authors' results.

## Issues Encountered
* When trying to use `Biobase::ExpressionSet` the assay data cannot have duplicates.  Originally, in Assignment 1 I found there were 6 genes with duplicates and kept them in.  I have decided to remove them from the dataset at this point partly due to this error and the fact that the duplicated genes are each duplicated once so in total each has two counts.  This does not seem like a significant amount of duplication and it seems like it might be due to an error in measurement for example.
* It was difficult making the column labels readable for the complex heatmap.  This was solved by changing the font size by adding the argument `column_names_gp = gpar(fontsize = 7)`.  Complex heatmap's other settings such as the width of each column can be changed too, for example `width = ncol(heatmapMatrix)*unit(2, "mm")`.

## Extra notes
* About half of the genes were differentially expressed both before and after correction.  This is quite surprising to me and makes me think the authors have potentially done some filtering of the data as their data analysis procedure is not well documented.
* In G:Profiler's R package `gprofiler2` they do not have Benjamini-Hochberg as an option for the correction method, so instead I opted to use FDR.
* After Assignment 1, I decided to redo the density without applying any log2, because when log2 was applied it seemed like most of the data was at zero and there was a long tail.  This can indicate the data was already log transformed.  After removing the log2 the plot had a distribution that more closely resembled the normal distribution and made more sense. 
* Remember to make sure assignment compiles with docker by using 
```bash
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image:winter2023 /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```

## References
1. Dang, Haiming, Yicong Ye, Xiliang Zhao, and Yong Zeng. 2020. “Identification of Candidate Genes in Ischemic Cardiomyopathy by Gene Expression Omnibus Database.” BMC Cardiovascular Disorders 20 (1): 1–10.
2. Gu, Zuguang, Roland Eils, and Matthias Schlesner. 2016. “Complex Heatmaps Reveal Patterns and Correlations in Multidimensional Genomic Data.” Bioinformatics 32 (18): 2847–49.
3. Gu, Zuguang, Lei Gu, Roland Eils, Matthias Schlesner, and Benedikt Brors. 2014. “Circlize Implements and Enhances Circular Visualization in r.” Bioinformatics 30 (19): 2811–12.
4. Kolberg, Liis, Uku Raudvere, Ivan Kuzmin, Jaak Vilo, and Hedi Peterson. 2020. “Gprofiler2–an r Package for Gene List Functional Enrichment Analysis and Namespace Conversion Toolset g: Profiler.” F1000Research 9.
5. Morgan, Martin. 2022. BiocManager: Access the Bioconductor Project Package Repository. https://cran.r-project.org/package=BiocManager.
6. Müller, Kirill, and Hadley Wickham. 2022. Tibble: Simple Data Frames.
7. R Core Team. 2022. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing. https://www.r-project.org/.
8. Ritchie, Matthew E, Belinda Phipson, DI Wu, Yifang Hu, Charity W Law, Wei Shi, and Gordon K Smyth. 2015. “Limma Powers Differential Expression Analyses for RNA-Sequencing and Microarray Studies.” Nucleic Acids Research 43 (7): e47–47.
9. Robinson, Mark D, Davis J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40.
10. Rosenbaum, Andrew N, Katherine E Agre, and Naveen L Pereira. 2020. “Genetics of Dilated Cardiomyopathy: Practical Implications for Heart Failure Management.” Nature Reviews Cardiology 17 (5): 286–97.
11. Sweet, Mary E, Andrea Cocciolo, Dobromir Slavov, Kenneth L Jones, Joseph R Sweet, Sharon L Graw, T Brett Reece, et al. 2018. “Transcriptome Analysis of Human Heart Failure Reveals Dysregulated Cell Adhesion in Dilated Cardiomyopathy and Activated Immune Pathways in Ischemic Heart Failure.” BMC Genomics 19: 1–14.
12. Wickham, Hadley. 2010. “Stringr: Modern, Consistent String Processing.” R J. 2 (2): 38.
———. 2016. Ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag New York. https://ggplot2.tidyverse.org/.
13. Wickham, Hadley, Romain François, Lionel Henry, and Kirill Müller. 2022. Dplyr: A Grammar of Data Manipulation. https://cran.r-project.org/package=dplyr.
14. Wickham, Hadley, and Maintainer Hadley Wickham. 2017. “Package ‘Tidyr’.” Easily Tidy Data with’spread’and’gather ()’Functions.