# Installation

At least on OnDemand github often complains about too many connection attempts. By using a ghg key you can circumvent this.

```r
remotes::install_github("OkosunLab/VariantHelpers",
                            auth_token = "ghg_yourkeygoeshere")
```

# [Minimum reporting statistics](https://github.com/OkosunLab/VariantHelpers/wiki/Morin-minimum-reporting-standards)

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
```

# Process VCF files

```r
## Take a vector of different folders and load variants into the variant helper class
Paths <- list("Mutect2" = "path/to/Mutect2/", "Vardict" = "path/to/Vardict/")
VCF <- variant_helper_from_folder_paths(paths = Paths, tumourPattern = "tumour", normalPattern = "normal")
```

## Tumour only calling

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
