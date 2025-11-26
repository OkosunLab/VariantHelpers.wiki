# Why to call consensus variants

When using multiple variant callers you can take the consensus of the calls from the different callers to filter out potential false calls.

[The Okosunlab somatic variant calling pipelines](https://github.com/OkosunLab/SnakemakePipelines) all have more than one variant caller avaliable to use.

# Upset plots

First we want to check the overlap of the variant callers. For this there is a function that will let you generate an [upset plot](https://en.wikipedia.org/wiki/UpSet_plot) coloured by your metadata column of choice.

Upset plots are a better way of comparing the overlap of multiple groups than Venn Diagrams. Venn Diagrams essentially stop being at all informative when you reach 5 + groups and are already pretty hard to quickly understand with 4 groups.

Upset graphs allow for a much better visualization of things shared between groups

```r
upset_by_caller(object = VCF, 
                category = Sample)
## You can specify the colours using a vector
upset_by_caller(object = VCF, 
                category = Sample,
                colours = c("vector", "of", "colours"))
## Even better - you can set up a named vector and use that throughout your code to standardise colours
sample_cols <- c("Sample1" = "#F48565", "Sample2" = "#85F465", "Sample3" = "#8565F4")
upset_by_caller(object = VCF, 
                category = Sample,
                colours = sample_cols)
```

# Creating a consensus list of variants

Looking at the upset plot will give you a decent idea of how many callers to accept.

If you want to be really strict you can take only variants called by ALL of the callers you have used, or you could be very lax and use variants called by any of your tools. 

```r
## Add the consensus calls to the consensus slot
## use all calls no matter how many callers picked them up
VCF <- add_consensus(VCF, min_caller = 1)
## use only calls found by 3 or more callers
VCF <- add_consensus(VCF, min_caller = 3)
```
