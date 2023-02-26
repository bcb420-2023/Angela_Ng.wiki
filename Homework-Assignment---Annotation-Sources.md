## Objective
* Find an annotation data set excluding GO and Reactome for human genes that adds functional, process, location, disease status, and etc to a set of genes.
## Duration
* Estimated time: 1 hour
* Actual time: 1 hour
## Procedure
1. Search online for databases relating to human genes.
2. Selected [Online Mendelian Inheritance in Man (OMIM)](https://www.omim.org/).
3. Answer questions pertaining to the data set.
4. Add annotation source to list of annotations on Student Wiki.
## Results
1. What sort of data is it? What sort of information does it offer us?

OMIM provides descriptions of the relationship between human genes and phenotypes.  It can be used to provide information on the gene function, gene structure, allelic variants, and more.  It also provides external links to other databases like Ensembl.


2. When and where was it published? Was it published?

OMIM was originally published as a series of 12 book editions between 1966 and 1998.  In 1985 an online version was created and in 1987 it became available to the general public.  In 2011 the new official website was launched and is currently being used.  It can be found at https://www.omim.org/.  

3. Is this annotation set updated regularly or is it a static source?

This annotation set is updated daily.

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

This data can be found by navigating to https://www.omim.org/ and using the search bar you can search for clinical features, phenotypes, genes of interest and more.  You can also download the data files or use their application program interface (API).

5. How is the data formatted and released? Does it exist in some sort of standard file format?

There are three main ways to access this data.  The first is through using the web interface and using the search bar.  Genes and phenotypes are described in separate entries and each has their own unique stable six-digit identifier called MIM numbers.  The OMIM entries have a structured free-text format.

The second way to access the data is through downloading the data in a txt file.  It is a tab-delimited file that links MIM numbers with NCBI Gene IDs, Ensembl Gene IDs, and HGNC Gene Symbols.

The third way is through their API.  It is a REST-based API that accepts requests made over HTTPS.  The response data can be in JSON or XML.

6. What identifiers are associated with these annotations?

Associated with these annotations are NCBI Gene IDs, Ensembl Gene IDs, and HGNC Gene Symbols.

## Conclusion and Outlook

Overall, this dataset appears to be rich in information for human genes ranging from gene functiom to allelic variants to animal models it has been expressed in.  It is updated daily and references information from credible sources such as Ensembl.  It is maintained by a credible organization, McKusick-Nathans Institute of Genetic Medicine, Johns Hopkins University School of Medicine.  This gives me confidence that this dataset is up to date, taken care of, and reliable.  

I took a look at a few entries for genes and the information is complete and well organized making it easy to understand and use.  There is also a consistent format across entries so all entries have the same format.  By collating information from many sources in an organized fashion and regularly maintaining it this provides a very valuable resource for anyone looking for genomic information.

## References
1. Amberger JS, Bocchini CA, Schiettecatte F, Scott AF, Hamosh A. OMIM.org: Online Mendelian Inheritance in Man (OMIM®), an online catalog of human genes and genetic disorders. Nucleic Acids Res. 2015 Jan;43(Database issue):D789-98. doi: 10.1093/nar/gku1205. Epub 2014 Nov 26. PMID: 25428349; PMCID: PMC4383985.
2. Online mendelian inheritance in man (OMIM). OMIM. (n.d.). Retrieved February 26, 2023, from https://omim.org/.