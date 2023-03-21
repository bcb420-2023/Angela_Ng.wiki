## Objective
* Practice using GSEA through the GUI of the Java application using a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes. 
* Perform a GSEA preranked analysis with set parameters.
## Duration
* Estimated time: 1 hour
* Actual time: 1.5 hours
## Procedure
1. Use the R snippet provided in lecture 10 to get the latest release from the Bader lab of gene sets.  The one used here is from March 2, 2023 and no IEA.
2. Download GSEA from the [Downloads page of GSEA](http://www.gsea-msigdb.org/gsea/downloads.jsp).
3. Import the gene set and rank file in the load data tab of the GSEA application.
4. Go to Run GSEAPreranked and set parameters
* Gene sets database- one downloaded from Bader lab
* Number of permutations- 1000
* Ranked list- [one provided](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* Collapse/Remap to gene symbols- No_Collapse
5. Under `Basic fields` use the following parameters:
* enrichment statistic- weighted
* maximum gene set size- 200
* minimum gene set size- 15
6. Click Run.
7. Once the analysis is done click the bar on the left where it shows reports and the status.  Then click `Success` and a popup of an html of the report will open in your default browser.
8. Read through the report and answer questions below.

## Results
**1.Explain the reasons for using each of the above parameters.**

The number of permutations was 1000, this is the default.  For a more stabilized p-value it can be increased to 2000, but it will take more time to run.  For an initial exploratory analysis, 1000 should be sufficient.  The ranked list is the one provided, we don't want GSEA to calculate the ranks on our data since it is RNASeq data and GSEA was originally built for microarray data.  Thus our ranks from edgeR (specialized for RNASeq) will give better results.  Set collapse/remap to gene symbols as `No_Collapse` since we've already mapped them to gene symbols so we don't want to remap them in GSEA.  The enrichment statistic is set to `weighted` this is the default and affects the enrichment score.  Maximum gene set size is set to 200, because some really large gene sets/pathways can be returned but it is better to have smaller more specific ones.  This is still a good size to get specific results but not limit our results too much.  The minimum gene set size is set to 15 to remove some of the noise or one-offs.

It is also important to use gene set permutation versus class label permutation.  The reason being we have RNASeq data and a precomputed ranked list so doing class label permutation would be suboptimal and would give a list worse than edgeR.

**2.What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**

**1.What is its pvalue, ES, NES and FDR associated with it.**

**2.How many genes in its leading edge?**

**3.What is the top gene associated with this geneset.**

**Mesenchymal**

* Top gene set returned: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

1. What is its pvalue, ES, NES and FDR associated with it.
* pvalue: 0.000 (Note I suspect it's just very small and cannot be shown due to rounding.)
* ES: 0.87
* NES: 2.55
* FDR: 0.000 (Note I suspect it's just very small and cannot be shown due to rounding.)

2. How many genes in its leading edge?
* 82 genes

3. What is the top gene associated with this geneset.
* top gene associated with gene set: FBN1

**Immunoreactive**

* Top gene set returned: HALLMARK_INTERFERON_ALPHA_RESPONSE

1. What is its pvalue, ES, NES and FDR associated with it.
* pvalue: 0.000 (Note I suspect it's just very small and cannot be shown due to rounding.)
* ES: -0.86
* NES: -2.88
* FDR: 0.000 (Note I suspect it's just very small and cannot be shown due to rounding.)

2. How many genes in its leading edge?
*  58 genes

3. What is the top gene associated with this geneset.
* top gene associated with gene set: PROCR

## Conclusion and Outlook

GSEA is a non-threshold gene set analysis meaning it doesn't use arbitrary cutoffs for differential expression significance as seen in thresholded gene set analysis.  This can allow a different set of pathways and results to be seen since there could be many genes that are weaker signals and are almost significant according to this threshold but do not reach it so they are not considered.  However, many weak signals can account for a stronger signal and thresholded gene set analysis would miss this.  

It is also important to note that a GSEA results in a list of biologial pathways but these pathways might still be very general and general thus are not that informative so it's important to play around with the settings and lower the gene set size for more specific results. 
 
When completing this homework assignment I found the GUI of GSEA easy to use and has a lot of useful information and functions such as seeing the status of your analysis, time taken, and how many times the gene set has been shuffled.  The results are also easy to interpret and in a user friendly format.  I can see why GSEA is popular among so many people and experimentalists as it is easy to use even for those with no coding background.

I am also surprised that a large amount of pathways show a p-value of 0 for the top results.  It's good that it means there are a lot of significant results however it makes it hard to compare so even if the p-values are really small it would still be nice to compare them, perhaps indicating a number times 10 to a negative exponent would be helpful when more details are clicked. 
 
## Extra notes
* Make sure to use gene set permutation and not class label permutation.
* Use the option to use your own ranked list by going to the `Run GSEAPreranked` tab versus `Run GSEA`.  This is because we have RNASeq data and GSEA was originally designed for microarray data so our ranked list from edgeR would be more appropriate and yield better results.
* The output files are stored under `/Users/user_on_my_computer/gsea_home/`
* To stop an analysis need to stop the application.
* You can also run GSEA from the command line.
* As the analysis is running if you click the line at the very bottom next to the time you can get a popup of the messages.  It shows how many times the gene set has been shuffled and how long it took.  It took 478s.
* Some values like the pvalue seem to be very small and show 0 due to rounding limitations.  I tried different result formats such as html vs plain text and couldn't find the number other than 0.
* Note the results show size of the gene set and details for the leading edge.  to calculate the number of genes in the leading edge, I did gene set size multiplied by the tags which is in percent.
* To get the top gene associated with the gene set click `Details` next to the pathway name in the results table and scroll to the bottom of the new page that opens.

## References
1. Subramanian, A., Tamayo, P., Mootha, V., Mukherjee, S., Ebert, B., & Gillette, M. et al. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings Of The National Academy Of Sciences, 102(43), 15545-15550. doi: 10.1073/pnas.0506580102
2. Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180