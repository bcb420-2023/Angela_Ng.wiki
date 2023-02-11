## Objective
Select an expression data set.  Clean and normalize the data set and add HUGO identifiers.
### Smaller objectives
## Duration
* Estimated time: 8 hours
* Actual time:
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
## Results
## Outlook 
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
## Key Notes
* When using the docker remember to navigate to the directory with my code for BCB420 first and use the command:
``` bash
docker run -e PASSWORD=changeit --rm -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
```
* The authors of this paper used GRCh37 as their reference genome while biomaRt has transitioned to using GRCh38. Initially, I tried the HUGO identifier mapping with GRCh38 and got 52094 mappings.  I was able to use an archived version of GRCh37 and got better results of 57974 mappings.  I was able to map all of the genes successfully.
## References
