## Objective
* Conduct non-thresholded gene set enrichment analysis.
* Visualize gene set enrichment analysis in Cytoscape.
* Perform interpretation and view results in greater detail.
* Perform a post-analysis looking at one of:
1. Specific transcription factors, microRNAs or drugs.
2. Choose a specific pathway or theme to investigate in more detail.
3. Look at the dark matter.

## Duration
* Estimated time:  hours
* Actual time:  hours

## Procedure
1. Get the differential expression data from Assignment #2 and calculate the ranked gene list.
2. Use GSEA in R to get a set of enriched genesets.
3. Answer questions in GSEA section of assignment.
4. In Cytoscape use the `EnrichmentMap` app to create an enrichment map.
5. Install WikiPathways in Cytoscape to annotate the network with the `AutoAnnotate` app.
6. Collapse the network with `AutoAnnotate`'s "Collapse All" feature.
7. Answer questions regarding the Cytoscape portion.
8. Answer questions in the Interpretation and detailed view of results section of assignment.
9. Download the Bader Lab gene sets for DrugTargets under Human.
10. Create gmt file with genes of interest reported from literature used to treat heart disease.
11. Add the selected drugs as signature gene sets to the network.
12. Answer post-analysis section questions.

## Results

## Outlook 

## Issues Encountered
* When annotating the enrichment map with AutoAnnotate and the option to layout clusters to minimize overlap was chosen it took a very long time. Instead, I opted to not select that box and it was much faster to compute.
  
## Key Notes
* Initially tried q-value of 0.1 but very few nodes.  When tried to make graph sparser by decreasing the p and q-values there were even fewer nodes.  To get more nodes and edges in the graph the q-value needs to be made more permissive in the enrichment map creation step.  Once the graph is created the max p and q-values correspond to the max value given when the network was created.
* To create the summary network go to AutoAnnotate panel on the left and click the hamburger menu then create summary networks.

## References
