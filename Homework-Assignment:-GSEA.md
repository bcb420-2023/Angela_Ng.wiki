## Objective
* Practice using GSEA through the GUI of the Java application using a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes. 
* Perform a GSEA preranked analysis with set parameters.
## Duration
* Estimated time: 1 hour
* Actual time:  hour
## Procedure
1. Use the R snippet provided in lecture 10 to get the latest release from the Bader lab of gene sets.  The one used here is from March 2, 2023 and no IEA.
2. Download GSEA from the [Downloads page of GSEA](http://www.gsea-msigdb.org/gsea/downloads.jsp).
3. Import the gene set and rank file in the load data tab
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

## Results
**1.Explain the reasons for using each of the above parameters.**
The 
**2.What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**
**1.What is its pvalue, ES, NES and FDR associated with it.**
**2.How many genes in its leading edge?**
**3.What is the top gene associated with this geneset.**
## Conclusion and Outlook

## Extra notes
* Make sure to use gene set permutation
* The output files are stored under `/Users/user_on_my_computer/gsea_home/`
* To stop an analysis need to stop the application.
* You can also run GSEA from the command line.
* As the analysis is running if you click the line at the very bottom next to the time you can get a popup of the messages.  It shows how many times the gene set has been shuffled and how long it took.  It took 478s.

## References
1. Subramanian, A., Tamayo, P., Mootha, V., Mukherjee, S., Ebert, B., & Gillette, M. et al. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings Of The National Academy Of Sciences, 102(43), 15545-15550. doi: 10.1073/pnas.0506580102
2. Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180