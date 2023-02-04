## Objective
* **Main objective**- 
### Smaller objectives
## Duration
* Estimated time: 
* Actual time:
## Procedure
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
## Key Notes

## References
