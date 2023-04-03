## Objective
* Conduct non-thresholded gene set enrichment analysis.
* Visualize gene set enrichment analysis in Cytoscape.
* Perform interpretation and view results in greater detail.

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

## Results

## Outlook 

## Issues Encountered

## Key Notes
* Initially tried q-value of 0.1 but very few nodes.  When tried to make graph sparser by decreasing the p and q-values there were even fewer nodes.  To get more nodes and edges in the graph the q-value needs to be made more permissive in the enrichment map creation step.  Once the graph is created the max p and q-values correspond to the max value given when the network was created.
## References
