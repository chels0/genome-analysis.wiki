## [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) description
FastQC is a software for easy quality control of Illumina reads. This is a good software to use before and after trimming the reads since you would beforehand know what to trim. After trimming you can check that the quality of the reads got better.

## Running FastQC?
FastQC was run with the command: fastqc /home/chels/genome-analysis/raw_data/RNA_raw_data ERR2036629_1.fastq.gz
See [code](https://github.com/chels0/genome-analysis/blob/main/code/05_fastqc_pre_preprocessing) for more details.

The file used was a raw read from the sample ERR2036629 forward strand. 

See [script](https://github.com/chels0/genome-analysis/blob/main/code/05_fastqc_pre_preprocessing) for details

## Results
The software gave several output files, among those a [HTML](https://github.com/chels0/genome-analysis/blob/main/analysis/05_fastqc_raw_reads/ERR2036629_1_fastqc.html) file showing the quality of the read. The following image and table are present in the HTML file.

![Skärmbild från 2021-05-03 15-09-19](https://user-images.githubusercontent.com/78474274/116879947-a067fd80-ac21-11eb-97f3-202aee3a7075.png)
![nedladdning](https://user-images.githubusercontent.com/78474274/116879911-95ad6880-ac21-11eb-83c8-66254b8930c5.png)

## Discussion
From the image one can observe that the read quality is rather good. Only the first few nucleotides and the last 20 nucleotides have worse quality. It is therefore reasonable to trim those bad nucleotides away.