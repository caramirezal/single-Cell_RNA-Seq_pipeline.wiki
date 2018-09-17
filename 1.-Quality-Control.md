Quality control of fastq sequences are described in [1_qc.bash](https://github.com/caramirezal/single-Cell_RNA-Seq_pipeline/blob/master/scripts/1_qc.bash) file. The following command shows how to implement a quality control using fastQC tool. 

`fastqc ../data/fastq/ERR1211176_1.fastq.gz -o ../reports/`

Quality control reports are stored in the reports directory. 