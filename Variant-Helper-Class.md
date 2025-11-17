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
library(VariantHelpers)
## single file
vcf <- process_vcf("path/to/file.vcf", tumourPattern = "tumour", normalPattern = "normal")
## list of files
vcfs <- process_VCFs(vector_of_vcfs, tumourPattern = "tumour", normalPattern = "normal")
## All the VCF files in a folder
vcfs <- process_folder("path/to/folder/", tumourPattern = "tumour", normalPattern = "normal")
```

You won't always have matched normal samples for your analysis. 

When reading VCF files which don't contain matched germline you can add the following options:

```
vcfs <- process_folder("path/to/folder/", tumourPattern = "tumour", tumourOnly = TRUE)
```