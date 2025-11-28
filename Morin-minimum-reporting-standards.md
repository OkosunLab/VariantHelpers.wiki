# Background

In [Minimal information for reporting a genomics experiment](https://pubmed.ncbi.nlm.nih.gov/36219881/), [Kostiantyn Dreval](https://pubmed.ncbi.nlm.nih.gov/?term=Dreval+K&cauthor_id=36219881) from the lab of [Ryan Morin](https://pubmed.ncbi.nlm.nih.gov/?term=Morin+RD&cauthor_id=36219881), set out a collection of statistics that should be reported for every genomics experiment.

The metrics can be found in the table below:

| Metric | Info | Tool | Type | Notes |
|---|---|---|---|------------------|
| Unique sample identifier | Sample metadata | | String | The unique identifier for the sample |
| Component | Sample metadata | | String | Category of sample type referring to experimental design (eg, tumor, normal, cell-free) |
| Tissue preservation | Sample metadata | | String | Category of preservation method for tissue/sample (eg, frozen, FFPE) |
| Sequencing assay type | Assay metadata | | String | Generic name for the assay used to generate the data (eg, WGS, WES) |
| Sequencing platform | Assay metadata | | String | Unambiguous name of sequencing platforms used to generate the data for the sample |
| Target capture regions URL | Assay metadata | | URL | Link to a BED format file that specifies the regions targeted for sequencing (when applicable) |
| Aligner | Analysis metadata | | String | Generic name for the workflow/software used to generate alignments (eg, bwa-mem, minimap2) |
| Genomic reference | Analysis metadata | | String | Exact version of the human genome reference used in the alignment of reads GRCh38 |
| Genomic reference URL | Analysis metadata | | URL | Link to human genome sequence |
| Average insert size | Quality metric | samtools stat | Integer | Average insert size|
| Average read length | Quality metric | samtools stat | Integer | Average read length|
| MeanCorrectedCoverage | Quality metric | picard CollectHsMetrics | Float | Mean coverage of targeted regions, correcting for overlapping regions |
| Pairs on diff chromosome | Quality metric | samtools stat | Integer | Pairs on different chromosomes collected from samtools|
| Total reads | Quality metric | samtools stat | Integer | Total number of reads per sample|
| Total uniquely mapped | Quality metric | samtools stat | Integer | Number of reads that map to genome|
| Total unmapped reads | Quality metric | samtools stat | Integer | Number of reads that did not map to genome|
| Proportion reads duplicated | Quality metric | samtools stat | Float | Proportion of duplicated reads collected from samtools |
| Proportion reads mapped | Quality metric | samtools stat | Float | Proportion of mapped reads collected from samtools |
| Proportion targets no coverage | Quality metric | picard CollectHsMetrics | Float | Proportion of targets that did not reach 1× coverage over any base |
| Proportion coverage 10× | Quality metric | picard CollectHsMetrics | Float | % targeted bases that achieves 10× or greater coverage |
| Proportion coverage 30× | Quality metric | picard CollectHsMetrics | Float | % targeted bases that achieves 30× or greater coverage |
| Proportion coverage 100× | Quality metric | picard CollectHsMetrics | Float | % targeted bases that achieves 100× or greater coverage|

**Table 1:** Minimum reporting information for NGS experiments. Adapted from [Dreval et al.](pubmed.ncbi.nlm.nih.gov/36219881/)

# Collecting reporting statistics

[Okosun Lab alignment pipelines]() implement both samtools stat and picard CollectHSMetrics. The VariantHelpers packages contains a few functions to collect all the relevant data together into a single dataframe and/or plot.

```r
metrics <- get_min_reporting_stats(
    ## Path to QC folder
    path = "QC/", 
    ## Pattern for final bam statistics
    ## Used to exclude stats generated from earlier steps (e.g. raw bam in UMI pipeline)
    pattern = ".con.txt"
    )
## Plot the metrics
plot_min_metrics(metrics)
## Split tumour and germline
plot_min_metrics(metrics, tumourPattern = "FFPE")
```