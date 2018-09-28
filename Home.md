**1. Intro**


The goal of this repository is to implement pipeline to analyze a RNA Single Cell Seq data from the [Illumina Bio-Rad ddSEQ single Cell Isolator](https://info.bio-rad.com/ww-ddseq.html?WT.mc_id=170714020570&WT.srch=1&WT.knsh_id=e50cb18e-db41-4521-9913-bfda8e0a1e87). An open tutorial written by Vladimir Kiselev on genomic format processing regarding RNA Single Seq data can be found [here](https://hemberg-lab.github.io/scRNA.seq.course/figures/flowchart.png), the following image is taken from that source.

![Single Cell RNA Seq pipeline](https://hemberg-lab.github.io/scRNA.seq.course/figures/flowchart.png)

The RNA Single Cell Data used to implement this pipeline consists of pair ended sequences from murine mESC cells publicly available [here](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-2600/samples/). 

**2. Quality control**

Quality control of fastq sequences are described in [1_qc.bash](https://github.com/caramirezal/single-Cell_RNA-Seq_pipeline/blob/master/scripts/1_qc.bash) file. The following command shows how to implement a quality control using fastQC tool. 

`fastqc ../data/fastq/ERR1211176_1.fastq.gz -o ../reports/`

Quality control reports are stored in the reports directory. 

**3. Trimming sequences**

TrimGalore tool can be used to trim fastq sequences. For documentation and installation instructions you can go to the github developer repository [here](https://github.com/FelixKrueger/TrimGalore). The following example performs trimming of nextera sequences already present in fastq lines.

`export PATH=$PATH:/usr/local/bin/cutadapt`

`export PATH=$PATH:/usr/local/bin/TrimGalore-0.4.5/` 

`trim_galore --nextera ../data/fastq/ERR1211176_1.fastq.gz -o ../data/` 

