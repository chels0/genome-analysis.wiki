## [DEseq2](http://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html.) description
DEseq2 is an R package for detecting differenatially expressed genes by comparing how the quantity of mapped RNA reads differ under different conditions. It uses the mapped read counts from htseq and estimates the variance-mean dependance (kolla upp vad detta innebär). One of the outputs of DEseq2 is a MA plot, where the log fold change for the conditions is plotted against the mean amount of reads for each gene. 

## Running DEseq2
DEseq2 was run with the following [R script](https://github.com/chels0/genome-analysis/blob/main/code/10_Deseq_script.R) in R.

DEseq2 outputs a report with the genes and their log fold change values. The report was filtered for log fold change values above 4 and below -4. 19 genes were found to be differentially expressed. These genes were extracted from the .gff file except for the genes which produced hypothetical proteins into a .txt to find the proteins the genes express.

Example code:
grep -E 'ID=IOIGBGAE_00985|ID=IOIGBGAE_01451|ID=IOIGBGAE_01452|ID=IOIGBGAE_01453|ID=IOIGBGAE_01454|ID=IOIGBGAE_01645|ID=IOIGBGAE_01844|ID=IOIGBGAE_02170|ID=IOIGBGAE_02173|ID=IOIGBGAE_02177|ID=IOIGBGAE_02179' ../03_prokka/assembly/assembly.gff > negative_fold_change_with_hypothetical_proteins.txt

grep -vwE "(hypothetical protein)" negative_log_change.txt > negative_log_change_no_hypothetical.txt

## Results
The result is visualized in a MA-plot where each dot represents a gene. The x-axis is the mean counts and on the y-axis is the log fold change for each gene. Log fold change is how the quantity changes from one condition to the other in logarithmic scale. In this case, the continuous condition is compared to the batch condition so the log fold change is how much the expression for the continuous culture is increased or decreased compared to the batch condition. On the positive y-axis the continuous culture has increased gene expression for each gene while on the negative y-axis the continuous culture has decreased gene expression for these genes. 

![](https://github.com/chels0/genome-analysis/blob/main/analysis/10_deseq/10_diff_exp_MA_plot.png)

Along with the plot, DEseq2 also outputted a [report](https://github.com/chels0/genome-analysis/blob/main/analysis/10_deseq/10_DiffExp_analysis_report.html) where each of the genes and their log fold change value is shown.

Information from the report was used to create two files for genes with [positive](https://github.com/chels0/genome-analysis/blob/main/analysis/10_deseq/positive_fold_change.txt) and [negative](https://github.com/chels0/genome-analysis/blob/main/analysis/10_deseq/negative_fold_change.txt) log fold change values where the gene product is shown.

## Discussion 
From the plot I can see that there are some genes with a very high positive log fold change value and that there are some genes that have a very low log fold change value. This would mean that the genes on the y-axis have at least 10⁴ higher expression values in the continuous condition than in the batch condition and that the genes on the x-axis have at least 10⁴ lower expression values in the continuous condition. The following tables shows which genes were over expressed for the two conditions and what their basic function is. Note that the function for each of the gene product was not determined in this particular species of bacteria.

|Product of overexpressed genes in continuous culture |Function                                     |
|-----------------------------------------------------|---------------------------------------------|
|Sulfite reductase [ferredoxin]             |Catalyze reaction from sulfite to sulfide    |                   
|Adenylylsulfate reductase subunit beta     |Catalyze reaction from APS to sulfide and AMP|
|Adenylylsulfate reductase subunit alpha    |Catalyze reaction from APS to sulfide and AMP|                      

|Product of overexpressed genes in batch culture|Function                                                           |
|--------------------------------------------|--------------------------------------------------------------------|
|Cbb3-type cytochrome c oxidase subunit CcoN1|catalyzes the reduction of oxygen to water                          |                                          
|Cation efflux system protein CusB           |Transmembrane transporter activity                                  |   
|Cation efflux system protein CusA           |Copper and silver restistance                                       |
|Cation efflux system protein CusC           |Copper and silver resistance                                        |
|Cytochrome c4                               |Intermediate electron donor in an anaerobic electron transport chain|
|Flagellar biosynthesis protein FlhF         |Flagellar biosynthesis                                              |
|Flagellar biosynthetic protein FlhB         |Flagellar biosynthesis                                              |
|Flagellar FliL protein                      |Flagellar biosynthesis                                              |

The original article found that the batch cultures had decreased counts of transcripts related to ATP synthesis compared to the continuous cultures. However, I do not think I can draw the same conclusions since they found more proteins relating to this than I did. However, yhe batch culture in the article had overexpressed genes relating to resistance of heavy metals. I have two genes directly relating to copper and silver resistance. Since copper is toxic to bacteria and chalcopyrite contains copper, this seems reasonable. According to the article, the batch culture had more expression of genes relating to motility. In my table, you can see that there are three proteinsc where the function relates to the synthesis of flagelles which is used for movement. All in all, the types of genes that were over or underexpressed in the continuous culture are similar to those the authors of the original article found.





