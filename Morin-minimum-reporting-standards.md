In [Minimal information for reporting a genomics experiment](pubmed.ncbi.nlm.nih.gov/36219881/) [Kostiantyn Dreval](https://pubmed.ncbi.nlm.nih.gov/?term=Dreval+K&cauthor_id=36219881) from the lab of [Ryan Morin](https://pubmed.ncbi.nlm.nih.gov/?term=Morin+RD&cauthor_id=36219881) set out a collection of statistics that should be reported for every genomics experiment.

| Metric | Info | Notes | Where to find this |
|------------------|------------------|------------------|------------------|
| Unique sample identifier | Identifier | The unique identifier for the sample | NA |
| Component | Sample metadata | Category of sample type referring to experimental design (eg, tumor, normal, cell-free) NA |  |
| Tissue preservation | Sample metadata | Category of preservation method for tissue/sample (eg, frozen, FFPE) NA |  |
| Sequencing assay type | Assay metadata | Generic name for the assay used to generate the data (eg, WGS, WES) NA |  |
| Sequencing platform | Assay metadata | Unambiguous name of sequencing platforms used to generate the data for the sample NA |  |
| Target capture regions URL | Assay metadata | Link to a BED format file that specifies the regions targeted for sequencing (when applicable)∗ NA |  |
| Aligner | Analysis metadata | Generic name for the workflow/software used to generate alignments (eg, bwa-mem, minimap2) bwa-mem |  |
| Genomic reference | Analysis metadata | Exact version of the human genome reference used in the alignment of reads GRCh38 |  |
| Genomic reference URL | Analysis metadata | Link to human genome sequence. URL GATK resources bundle |  |
| Average insert size | Quality metric | Average insert size collected from samtools. Integer samtools stat |  |
| Average read length | Quality metric | Average read length collected from samtools. Integer samtools stat |  |
| MeanCorrectedCoverage | Quality metric | Mean coverage of whole genome or targeted regions, correcting for overlapping regions of reads, collected from Picard. Number |  |
| Pairs on diff chromosome | Quality metric | Pairs on different chromosomes collected from samtools. Integer samtools stat |  |
| Total reads | Quality metric | Total number of reads per sample. Integer samtools stat |  |
| Total uniquely mapped | Quality metric | Number of reads that map to genome. Integer samtools stat |  |
| Total unmapped reads | Quality metric | Number of reads that did not map to genome. Integer samtools stat |  |
| Proportion reads duplicated | Quality metric | Proportion of duplicated reads collected from samtools. Number samtools stat |  |
| Proportion reads mapped | Quality metric | Proportion of mapped reads collected from samtools. Number samtools stat |  |
| Proportion targets no coverage | Quality metric | Proportion of targets that did not reach 1× coverage over any base. Number∗ Picard. |  |
| Proportion coverage 10× | Quality metric | Proportion of all reference bases for WGS or targeted bases that achieves 10× or greater coverage Picard. |  |
| Proportion coverage 30× | Quality metric | Proportion of all reference bases for WGS or targeted bases that achieves 30× or greater coverage Picard. |  |
| Proportion coverage 100× | Quality metric | Proportion of all reference bases for WGS or targeted bases that achieves 100× or greater coverage∗ Picard. |  |