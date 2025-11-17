# Contents

1. [Class construction](#class-construction)
1. [Slots](#Slots)

# Class construction

Storing variant calls from multiple different variant callers can lead to multiple object needing to be managed, so I built a single class object to hold them all instead!

## Slots

The class contains the following slots

Slot | Type | Purpose | Notes
--- | --- | --- | ---
Callers | list | stores a dataframe of variant calls from each caller | 
Samples | vector | vector of sample names | 
Consensus | dataframe | stores a dataframe of [consensus variant calls]() | 
CallIDs | vector | | 
meta.data | dataframe | meta data for the samples | 
misc | list | no set use | 
info | list | | 

## Creation

There are several functions that can automate the creation of this class from the raw calls

```r
## Load file skipping the ## comment lines
VCF <- read_VCF(file)
## Split VEP annotations
VCF <- split_vep(VCF)
## Split the tumour column and name using the format column
VCF <- split_format(VCF, ...)
## Get standardised columns for Depth, RDP, ADP, AF, RDF, RDR, ADF, ADR
VCF <- process_counts(file, VCF, ...)
```