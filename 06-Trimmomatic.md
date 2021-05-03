## What is [Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)?
Trimmomatic is a tool for trimming illumina reads. Trimmomatic can trim away the adapters used when sequencing with Illumina. 

## How did I run Trimmomatic?
Trimmomatic was run with the command:

 java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE ../../raw_data/RNA_raw_data/ERR2036629_1.fastq.gz ../../raw_data/RNA_raw_data/ERR2036629_2.fastq.gz ERR2036629_P1_paired.fastq.gz ERR2036629_P1_unpaired.fastq.gz ERR2036629_P2_paired.fastq.gz ERR2036629_P2_unpaired.fastq.gz  ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/snowy/adapters/TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:20 TRAILING:20 MINLEN:36

$TRIMMOMATIC_HOME is the path: /sw/apps/bioinfo/trimmomatic/0.36/snowy/

Flag meanings: 

PE - paired end, used since the reads come from paired end sequencing

ILLUMINACLIP - cuts illumina specific things away, for example adapters

LEADING: Cuts bases from beginning

TRAILING: Cuts bases from end of sequence

MINLEN: Read is removed if smaller than minlen

See [code](https://github.com/chels0/genome-analysis/blob/main/code/06_trimmomatic_script.sh) for details

## Results
The results were trimmed forward, reverse, paired and unpaired reads.

## Discussion
How good the trimming is discussed in section [07 Trimmed RNA read quality check with FastQC](https://github.com/chels0/genome-analysis/wiki/07-Trimmed-RNA-Quality-check-with-FastQC)