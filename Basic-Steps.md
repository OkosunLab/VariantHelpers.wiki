# Installation

```r
remotes::install_github("OkosunLab/VariantHelpers")
```

At least on OnDemand github often complains about too many connection attempts. By using a ghg key you can circumvent this.

```r
remotes::install_github("OkosunLab/VariantHelpers",
                            auth_token = "ghg_yourkeygoeshere")
```

# [Minimum reporting statistics](https://github.com/OkosunLab/VariantHelpers/wiki/Morin-minimum-reporting-standards)

Extract and plot sequencing metrics as described in [Dreval et al. 2021](https://pubmed.ncbi.nlm.nih.gov/36219881/).

```r
metrics <- get_min_reporting_stats(
    ## Path to QC folder
    path = "QC/", 
    ## Pattern for final bam statistics
    pattern = ".con.txt"
    )
## Plot the metrics
plot_min_metrics(metrics)
```

# [Process VCF files](https://github.com/OkosunLab/VariantHelpers/wiki/Processing-VCF-files)

VCF files need to be cleaned up a little prior to being usable in R. Each variant caller will produce slightly different output so we have a suite of tools to help standardise them.

The below will take a list of folders containing VCF files and process them into a VariantHelpers object. The names of the list items will be used to identify calls.

```r
## Take a vector of different folders and load variants into the variant helper class
Paths <- list("Mutect2" = "path/to/Mutect2/", "Vardict" = "path/to/Vardict/")
VCF <- variant_helper_from_folder_paths(paths = Paths, tumourPattern = "tumour", normalPattern = "normal")
```

## Tumour only calling

If samples are from tumour only sequencing add tumourOnly = TRUE

```r
VCF <- variant_helper_from_folder_paths(paths = Paths, tumourOnly = TRUE)
```

# Filtering

```r
VCF.filtered <- filter_vars(VCF, vaf = 0.25, depth = 100, alt.depth = 10, plotStats = TRUE)
```

Check the filer stats and decide whether you wish to continue

```r
VCF.filtered <- filter_vars(VCF, vaf = 0.25, depth = 100, alt.depth = 10)
```

# Call QC

```r
## Plot the variants called by each vartiant caller.
variants_by_caller(VCF, category = Sample)
## Plot VAFs across caller
stats_by_caller(TIER, category = Patient, Stat = AF)
## Plot depths across caller
stats_by_caller(TIER, category = Patient, Stat = DP)
```

This can let you check for caller specific issues with your variant calling.

# [Consensus](https://github.com/OkosunLab/VariantHelpers/wiki/Calling-consensus-variants)

```r
upset_by_caller(object = VCF, 
                category = Sample)
```

## Creating a consensus dataframe of variants

```r
## Add the consensus calls to the consensus slot
VCF <- add_consensus(VCF, min_caller = 1)
## Get consensus calls
return_consensus(VCF)
```
