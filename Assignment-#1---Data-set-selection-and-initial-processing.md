## Objective
Select an expression data set.  Clean and normalize the data set and add HUGO identifiers.

## Duration
* Estimated time: 8 hours
* Actual time: 16 hours

## Procedure
1. Use the GEOMetadb package from Bioconductor to select a bulk RNASeq dataset that interests me and meets the assignment requirements.  Requirements for this dataset are:
* A dataset of native, healthy human cells or tissue
* An interesting experiment where the conditions reflect some biological property like a physiological response
* Coverage is as complete as possible, i.e. measures expression fro greater than a small subset of genes
* High quality experiment with biological replicates performed with mature experimental platforms and best-practice procedures
2. Claim the dataset on the Student Wiki and have it approved.
3. Read the associated paper to gain a better understanding of the dataset and what methods they have used to produce the data.
4. Download the data from GEO. 
5. Do some initial exploration of the data.  Look into the data set to see number of rows (genes), columns (samples), and how they encode the samples from different cohorts.  See if there are any duplicate genes which can arise from things like non-codings RNAs.
6. Map the ensembl IDs provided to HUGO identifiers.
7. Perform exploratory analysis such as making a box plot and density plot for the data as is.
8. Perform TMM normalization to see if the data was already normalized using edgeR.
9. Create boxplots and density plots with the normalized data to see the difference between pre and post normalized data.
10. Explore the normalized data further with an MDS plot, BCV plot, and mean-variance plot.
11. Interpret and document results.  Answer discussion questions.

## Results
The data set [GSE116250](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE116250) has been chosen.  It is now normalized and low count variants with mean RPKM less than 5 across samples have been filtered out as the authors of the paper did.  This is to account for lowly expressed genes that might be from technical errors or other issues.  The data set is normalized within each sample with RPKM and when looking at the data i follows a normal distribution and in the boxplots their medians are comparable indicating the samples are comparable with each other as well.

## Outlook 
During this assignment I encountered some of the issues covered in lecture that currently exist in the field of bioinformatics and computational biology.  The main one I experienced was with regard to the lack of standardization on GEO.  Although standards like MIAME and MINSEQE exist, I feel like these are not enough as it is just a recommendation.  The first most critical element in MIAME is the inclusion of raw data and the sixth is essential laboratory and data processing protocols.

The biggest challenge I faced during this assignment was the data being in an already normalized form, RPKM, vs in raw counts and not having clear and detailed data processing protocols.  Both of these violate MIAME's criteria.  Having data in RPKM made it more challenging to do my exploratory analysis, because it is normalized for within sample comparisons so it is not ideal and sometimes it not possible for comparisons between different samples.  The authors also did not mention whether they did normalization for between sample comparisons. 

I also found comparing the normalized and pre-normalized results challenging.  The reason being after calculating the normalization factors I needed to convert it back to RPKM so I can compare pre and post normalized RPKM.  The authors didn't provided gene lengths which are needed for RPKM so I had to get them myself.  The results from post normalization also seemed strange to me as it drastically changed the data.  My intuition tells me there can be several reasons for this.  One being edgeR TMM normalization is usually done on raw counts so doing it on RPKM can cause potential issues and secondly since I had to manually get the gene lengths these could have been different from the ones used by the authors.

Overall, this assignment has taught me it's important to document and share as much of the process as possible both for benefits of others wanting to use the data and your future self.  Going forward for future analyses I will need to pay closer attention to how the authors did the analyses with RPKM data as it will most likely be different than having normalized count data.

## Issues Encountered
1. When trying to look for datasets with the GEOmetadb Bioconductor package I got an error:
`trying URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz'
Error in download.file(url_geo, destfile = localfile, mode = "wb") : 
  cannot open URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz'
In addition: Warning message:
In download.file(url_geo, destfile = localfile, mode = "wb") :
  cannot open URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz': HTTP status was '404 Not Found'`
From an [online forum](https://support.bioconductor.org/p/102790/) and the class discussion board it seems the issue was due to the wrong link being provided when they migrated to AWS.  The solution was to download the file manually from https://gbnci.cancer.gov/geo/GEOmetadb.sqlite.gz as specified in their [GitHub](https://github.com/zhujack/GEOmetadb/blob/master/R/getSQLiteFile.R) and unzip it in my working directory.
2. In lecture the sample data set provided raw counts data while mine had RPKM.  After doing some research I found there are differences between the two data types and the same methods cannot be used in exploratory analysis since RPKM has already normalized within each sample.  Additionally, RPKM is harder to compare across different samples.
3. The paper did not mention whether or not the data has been normalized between samples as well.  After trying to normalize the RPKM data with TMM normalization the data seemed to have dramatically changed in terms of density.  All of the data seems to be centred around 0.  Since the data dramatically changed and the pre-normalized data followed a normal distribution and the median of the boxplots were very tidy I concluded it is safer to use the data as is and the data must have been posted normalized. 
4.  When trying to normalize the data with TMM I needed to convert it back to RPKM to compare to the original data, but the gene lengths weren't provided and they're essential to RPKM.  Thus I had to go back to biomaRt, find the gene start and end positions, and calculate them.

## Key Notes
* The authors of this paper used GRCh37 as their reference genome while biomaRt has transitioned to using GRCh38. Initially, I tried the HUGO identifier mapping with GRCh38 and got 52094 mappings.  I was able to use an archived version of GRCh37 and got better results of 57974 mappings.  I was able to map all of the genes successfully.
* When using the docker remember to navigate to the directory with my code for BCB420 first and use the command:
``` bash
docker run -e PASSWORD=changeit --rm -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
```
* Recommendations are usually there for good reason and should be followed such as MIAME recommendations.
* Using bibtex makes citations much easier.  Get the bibtex for each paper, put them in a `.bib` file and mention to use that file in the header of the Rmd file.
* It's important to know your data thoroughly and think about what techniques will work best for your data. 
## References
