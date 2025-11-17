Welcome to the VariantHelpers wiki!


# Quickstart

## Installation

To install the package you can use the following:

```r
remotes::install.github("OkosunLab/VatiantHelpers")
```

However the package is currently private so you need to provide github some credentials to be able to download the package. The simplest way to do this is to generate a ghg keey for your account and pass it in the install call:

```r
remotes::install_github("OkosunLab/VariantHelpers",
                            auth_token = "ghg_yourkeygoeshere")
```

## Process VCF files

Run the full variant processing pipeline

```r
library(VariantHelpers)
## single file
vcf <- process_vcf("path/to/file.vcf", tumourPattern = "tumour", normalPattern = "normal")
## list of files
vcfs <- process_VCFs(vector_of_vcfs, tumourPattern = "tumour", normalPattern = "normal")
## All the VCF files in a folder
vcfs <- process_folder("path/to/folder/", tumourPattern = "tumour", normalPattern = "normal")
```
