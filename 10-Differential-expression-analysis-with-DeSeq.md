## What is DeSeq2?
DEseq2 is an R package for detecting differenatially expressed genes by comparing how the quantity of mapped RNA reads differ under different conditions. http://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html. It uses the mapped read counts from htseq and estimates the variance-mean dependance (kolla upp vad detta innebär). One of the outputs of DEseq2 is a MA plot, where the log fold change for the conditions is plotted against the mean amount of reads for each gene. 

## How did I run DEseq2?
DEseq2 was run with the following [code](https://github.com/chels0/genome-analysis/blob/main/code/10_Deseq_script.R)

## Results
The result is visualized in a MA-plot where each dot represents a gene. The x-axis is the mean amount of reads and on the y-axis is the log fold change for each gene. On the positive y-axid is one of the conditions and on the negative y-axis is the other condition. The value on the y-axis will indicate the expression difference between the conditions. For example, a dot with y value of 3 means that in that gene, the expression value is 3 times higher in that condition compared to the other condition. A y value of -3 means that in that gene, the expression value is 3 times lower in that condition compared to the other condition.


## Discussion
