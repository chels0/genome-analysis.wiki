## What is DeSeq2?
DEseq2 is an R package for detecting differenatially expressed genes by comparing how the quantity of mapped RNA reads differ under different conditions. http://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html. It uses the mapped read counts from htseq and estimates the variance-mean dependance (kolla upp vad detta innebär). One of the outputs of DEseq2 is a MA plot, where the log fold change for the conditions is plotted against the mean amount of reads for each gene. 

## How did I run DEseq2?
DEseq2 was run with the following [code](https://github.com/chels0/genome-analysis/blob/main/code/10_Deseq_script.R)

DEseq2 outputs a report with the genes and their log fold change values. The report was filtered for log fold change values above 4 and below -4. 16 genes were found to be overexpressed or underexpressed. These genes were extracted from the .gff file except for the genes which produces hypothetical proteins into a .txt to find the proteins the genes express.

Example code:
grep -E '01186|01188|01192|01527|01729|01920|01921|01922|02384' ../03_prokka/assembly/assembly.gff > negative_log_change.txt 
grep -vwE "(hypothetical protein)" negative_log_change.txt > negative_log_change_no_hypothetical.txt

## Results
The result is visualized in a MA-plot where each dot represents a gene. The x-axis is the mean amount of reads and on the y-axis is the log fold change for each gene. On the positive y-axid is one of the conditions and on the negative y-axis is the other condition. The value on the y-axis will indicate the expression difference between the conditions. For example, a dot with y value of 3 means that in that gene, the expression value is 3 times higher in that condition compared to the other condition. A y value of -3 means that in that gene, the expression value is 3 times lower in that condition compared to the other condition.

Along with the plot, DEseq2 also outputted a report where each of the genes and their log fold change value is shown.

Information from the report was used to create two files for genes with positive and negative log fold change values where the gene product is shown.

## Discussion 
From the results I have four genes with positive log fold change values and five genes with negative log fold values. None of these genes are highly differentially expressed in the authors data. Only two of the genes can be found in the authors data, but they are not highly differentiated. Why this is could be because of an error with either the annotation or the assembly. 

The authors conclude that genes related to motility and ATP syntehsis were very differianteiatied between the two groups. However this is nothing that I conclude from my results. 
