# **1. Intro**

The goal of this repository is to implement a pipeline to analyze a RNA Single Cell Seq data from the [Illumina Bio-Rad ddSEQ single Cell Isolator](https://info.bio-rad.com/ww-ddseq.html?WT.mc_id=170714020570&WT.srch=1&WT.knsh_id=e50cb18e-db41-4521-9913-bfda8e0a1e87). An open tutorial written by Vladimir Kiselev on genomic format processing regarding RNA Single Seq data can be found [here](https://hemberg-lab.github.io/scRNA.seq.course/index.html). The RNA Single Cell Data used to implement this pipeline consists of pair ended sequences from murine mESC cells publicly available [here](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-2600/samples/). You can download two example pair end fastq files typing the following commands:

`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR523/ERR523111/ERR523111_1.fastq.gz`

`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR523/ERR523111/ERR523111_2.fastq.gz`

In this wiki fastq files are stored in data/fastq firectory.

# **2. Quality control**

Download and Install FastQC tool using the following commands:

`wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.7.zip`

`unzip fastqc_v0.11.7.zip`

`sudo mv FastQC/ /usr/local/bin/`

`chmod +x /usr/local/bin/FastQC/fastqc`

More information about fastQC installation can be found [here](https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc). Quality control of fastq sequences are described in [1_qc.bash](https://github.com/caramirezal/single-Cell_RNA-Seq_pipeline/blob/master/scripts/1_qc.bash) file. The following command shows how to implement a quality control using fastQC tool. 

`fastqc ../data/fastq/ERR1211176_1.fastq.gz -o ../reports/`

Quality control reports are stored in the reports/ directory. 

# **3. Trimming sequences**

*TrimGalore* tool can be used to trim fastq sequences. For documentation and installation instructions you can go to the github developer repository [here](https://github.com/FelixKrueger/TrimGalore). In order to install TrimGalore you need first to install cutadapt. The easiest way to do it is using pip according to its [documentation](https://cutadapt.readthedocs.io/en/stable/installation.html) web page. Pip can be installed by using:

`sudo apt-get install python-pip`

You may want to update pip by typing:

`pip install --upgrade pip`

As described [here](https://www.rosehosting.com/blog/how-to-install-pip-on-ubuntu-16-04/). The cutadapt can be installed using the following command line:

`pip install --user --upgrade cutadapt`

This will install cutadapt in the $HOME/.local/bin directory and makes it accesible to the current environment. Install TrimGalore by using the following commands:

`curl -fsSL https://github.com/FelixKrueger/TrimGalore/archive/0.4.5.tar.gz -o trim_galore.tar.gz`

`sudo mv TrimGalore-0.4.5/ /usr/local/bin/`

`export PATH=$PATH:/usr/local/bin/TrimGalore-0.4.5/`

The following example performs trimming of nextera sequences already present in fastq lines.

`trim_galore --nextera ../data/fastq/ERR1211176_1.fastq.gz -o ../data/` 

TODO: [Pair end](https://www.biostars.org/p/236172/) modification.


# **4. Alignment**

The first step for sequence alignment of *fasta* sequence to a reference genome is getting *vcf* files for sequence annotation from ensembl data bases. [Here](http://www.sthda.com/english/wiki/tophat2-download-build-reference-genome-and-align-the-reads-to-the-reference-genome) you can find some instructions for downloading a genome reference from different repositories. Here, Ensemble genome files were used as provided in this [link](ftp://ftp.ensembl.org/pub/release-93/fasta/mus_musculus/dna/). Of the many .fa.gz files stored in the repository the file tagged toplevel contains integraded information about all the chromosomes. You can download this file by using the following command line: 

`wget ftp://ftp.ensembl.org/pub/release-93/fasta/mus_musculus/dna/Mus_musculus.GRCm38.dna_sm.toplevel.fa.gz`   

Reference genome must be build before aligment. In order to do that *bowtie2* can be used. To install bowtie2 you can go go to its [repository](https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.3.4.3/) and download a file similar to bowtie2-2.3.4.3-source.zip. Tips for *bowtie2* installation can be found [here](https://www.biostars.org/p/51830/). Then, unzip the file and export to the local environment as follows:

`unzip ~/Downloads/bowtie2-2.1.0-linux-x86_64.zip`

`sudo mv bowtie2-2.1.0/ /usr/local/bin/`

`export PATH=$PATH:/usr/local/bin/bowtie2-2.1.0`

In the first command the `~/Downloads/` path can change depending on the directory where bowtie file was downloaded. Another option is to install it via command line using conda, following this [instructions](https://anaconda.org/bioconda/bowtie2). The following command can be used to build a indexed genome in order to perform fasta/q alignment:

`bowtie2-build -p 7 -f data/reference_genome/Mus_musculus.GRCm38.dna_sm.toplevel.fa.gz data/bowtie2_index/Mus_musculus_GRCm38` 

The results of this process are stored in .bt2 files tagged with Mus_musculus_GRCm38 (Mus_musculus_GRCm38.X.bt2). They must be provided along with fastq files to perform the alingment of the sequences as shown next. More info about the previous aligment method can be found [here](http://www.sthda.com/english/wiki/tophat2-download-build-reference-genome-and-align-the-reads-to-the-reference-genome).

`bowtie2 -x data/bowtie2_index/Mus_musculus_GRCm38 --threads 3 --end-to-end --very-fast -1 data/fastq/ERR523111_1.fastq.gz -2 data/fastq/ERR523111_2.fastq.gz -S alignment.sam`

The output stored in the alignment.sam file in [sam format](https://samtools.github.io/hts-specs/SAMv1.pdf). 

Another aligment method can be carried out with *STAR* tool. The documentation of STAR can be found [here](https://github.com/alexdobin/STAR). *STAR* installation can be done using the following commands:

`wget https://github.com/alexdobin/STAR/archive/2.6.0a.tar.gz`

`cd source/STAR-2.6.0a/source`

`sudo mv STAR-2.6.0a/ /usr/local/bin/`

`export PATH=$PATH:~/.local/bin/STAR-2.6.0a/source`

Sorting and indexing bam files can be done using the following samtools command:

`samtools sort -o data/bam/sorted.bam data/bam/alignment.bam`

This process improves time performance experience by user for the next process of quantification. See [this](https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/04_alignment_quality.html) for a good introduction to BAM files and [this](https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/04_alignment_quality.html) forum for details on the used samtool command. 

## 5. RNA Quantification

In order to perform RNA quantification sam files most be converted to .bam files using *samtools*. The *samtools* software can be installed by using the following commands:

`wget https://github.com/samtools/samtools/releases/download/1.9/samtools-1.9.tar.bz2`

`tar -xjvf samtools-1.9.tar.bz2`

`cd samtools-1.9/`

`./configure --prefix=/usr/local/`

The last command will set installation to /usr/local/bin directory. Then

`make`

`sudo make install`

Documentation and information to install *samtools* can be found [here](http://www.htslib.org/download/). 

`samtools view -Sb data/sam/alignment.sam > data/bam/alignment.bam`

[Download](https://sourceforge.net/projects/subread/files/subread-1.6.3/) *subread* tool.

`wget https://sourceforge.net/projects/subread/files/subread-1.6.3/subread-1.6.3-Linux-x86_64.tar.gz`

`tar -zxvf subread-1.6.3-Linux-x86_64.tar.gz`

`sudo mv subread-1.6.3-Linux-x86_64/ /usr/local/bin`

`export PATH=$PATH:/usr/local/bin/subread-1.6.3-Linux-x86_64/bin/`

Download gtf reference stored in ensembl [repository](http://www.ensembl.org/info/data/ftp/index.html) by typing:

`wget ftp://ftp.ensembl.org/pub/release-94/gtf/mus_musculus/Mus_musculus.GRCm38.94.gtf.gz`

`gunzip Mus_musculus.GRCm38.94.gtf.gz`

Then, [*featureCounts*](http://bioinf.wehi.edu.au/featureCounts/) library stored in the subread tool can be used to perform quantification. See [this](http://bioinf.wehi.edu.au/RNAseqCaseStudy/) reference for using featureCounts within R.

`featureCounts -Q 30 -p -a data/gtf_reference/Mus_musculus.GRCm38.94.gtf -o data/quantification data/bam/alignment.bam`

The output is a .tsv file named *quantification*.  

## 6. Sample normalization

*TODO* [See](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/).