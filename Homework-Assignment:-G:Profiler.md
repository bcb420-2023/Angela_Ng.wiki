## Objective
* Use g:Profiler on a [given list of genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) to run an enrichment analysis with certain parameters and answer follow up questions.
## Duration
* Estimated time: 1 hour
* Actual time: 1 hour
## Procedure
1. Go to g:Profiler and copy paste the gene list into the query box.
2. Change the parameters in g:Profiler
* Data sources- Reactome, Go biological process, and Wiki pathways
* Multiple hypothesis testing- Benjamini hochberg
* All results
* No electronic GO annotations
3. Click "Run query" to run enrichment analysis.
4. Some gene names mapped to multiple ensembl IDs so choose "Select the Ensembl ID with the most GO annotations (for all; first if the same)".  
5. Rerun query with updated IDs.
6. Answer questions based on what g:Profiler returned in the enrichment analysis.
## Results
**1. What is the top term returned in each data source?**

GO Biological Process: immune system process <br>
Reactome: immune system <br>
Wiki pathways: allograft rejection

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

GO Biological Process: immune system process has 2683 genes <br>
Reactome: immune system has 2041 genes <br>
Wiki pathways: allograft rejection has 88 genes

**3. How many genes from our query are found in the above genesets?**

GO Biological Process: 290 genes in immune system process from our query are found in the above genesets <br>
Reactome: 220 genes in immune system from our query are found in the above genesets <br>
Wiki pathways: 32 genes in allograft rejection from our query are found in the above genesets

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Limiting the size of the returned genesets changed the results for GO biological process and Reactome.  The new results are
GO Biological Process: Antigen processing and presentation (108 genes and 42 in common with our query) <br>
Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (181 genes and 47 in common with our query) <br>
Wiki pathways: Allograft rejection (88 genes and 32 in common with our query)

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

From lecture the 4 subtypes of ovarian cancer are differentiated, immunoreactive, mesenchymal, and proliferative.  Based on the gene list being enriched in pathways related to the immune system, I suspect this list represents the immunoreactive subtype.

**6.Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

When gene set size was limited to 5 to 200 there were no annotations of TFEC found in any of the pathways returned by g:Profiler.  Changing the gene set size back to 1 to 1000 there were also no annotations of TFEC found in Reactome and Wiki pathways.  However, in GO Biological Process it showed annotations in response to stimulus, response to stress, cellular response to stimulus, and positive regulation of biological process.  These terms are still pretty general indicating it is rather high on the hierarchy and thus were filtered out when the gene set size was limited. 

## Conclusion and Outlook

In the given geneset it is most likely the immunoreactive subtype of ovarian cancer due to its enrichment in immune system related pathways. 
 During this process g:Profiler was very quick and easy to use.  It is a very useful tool for identifying what biological processes might be occurring in a given sample.

## Extra notes
* Choose Benjamini hochberg since corrects for multiple hypothesis testing and not as stringent as Bonferroni.
* In first pass don't include those inferred from electronic annotations, because want the best quality.
* Limiting the size of returned gene sets can change the results, because GO is hierarchy so terms are propagated up and get enrichment in parent.  Limiting the size of the returned gene sets gives more specific gene sets.

## References
1. Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H., & Vilo, J. (2019). g: Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). _Nucleic acids research_, 47(W1), W191-W198.
2. Verhaak, R. G., Tamayo, P., Yang, J. Y., Hubbard, D., Zhang, H., Creighton, C. J., ... & Meyerson, M. (2012). Prognostically relevant gene signatures of high-grade serous ovarian carcinoma. _The Journal of clinical investigation_, 123(1).