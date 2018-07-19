### Directory hierarchy

The directories in master layer can be categorized into **[data](https://github.com/yiming-kang/rnaseq_pipe/wiki/Directories/#data)**, **[code](https://github.com/yiming-kang/rnaseq_pipe/wiki/Directories/#code)**, and **[module](https://github.com/yiming-kang/rnaseq_pipe/wiki/Directories/#module)**. **Data** includes genomic data, sequencing reads, and sample metadata. **Code** includes backbone code as well as SLURM job scripts generated for pipeline modules. **Module** includes reads alignment, expression quantification, differential expression analysis, and quality assessment. The child layer of pipeline module is the tools used (this allows the flexible change in the flavor of alternative tools); the grandchild layer is the sample with a prefix `<genotype-sampleID>`. 

***

#### Data 
- `<genome>` contains genome sequence, gene annotation, and gene list
```
├── <genome>
│   ├── <genome>.fasta
│   ├── <genome>.gtf/gff
│   ├── <genome_index>
│   └── <gene_list>
```
- `sequence` contains RNA-seq reads files
```
├── sequence
│   ├── run_<xxx>_samples
│   │   ├── <read_file_1>.fastq[.gz]
│   │   ├── <read_file_2>.fastq[.gz]
│   │   └── ...
│   ├── run_<yyy>_samples
│   └── ...
```
- `metadata` contains [metadata sheets](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#1-metadata-files) of individual RNA-seq batches, and [sample summary sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#2-sample-summary)
```
├── metadata
│   ├── <metadata_file_batch1>.xlsx
│   ├── <metadata_file_batch2>.xlsx
│   ├── ...
│   └── sample_summary.xlsx
```

***

#### Code
- `tools` contains all code files
```
├── tools
│   ├── qc_config.yaml
│   ├── <python_code>
│   └── <r_code>
```
- `job_scripts` contains the generated job scripts to be submitted to SLURM
```
├── job_scripts
│   ├── lookup_files
│   ├── <slurm_job1>.sbatch
│   ├── <slurm_job2>.sbatch
│   └── ...
``` 
- `log` contains logs of SLURM jobs

***

#### Module
- `alignment` contains the reads alignment and alignment info
```
├── alignment
│   └── novoalign
│       ├── <genotype-sample1>
│       │   ├── aligned_reads_sorted.bam
│       │   ├── novoalign.log
│       │   └── novosort.log
│       ├── <genotype-sample2>
│       └── ...
```
- `expression` contains the gene expression files and read count matrices
```
├── expression
│   ├── htseq
│   │   ├── <genotype-sample1>
│   │   │   ├── cds_count.tsv
│   │   │   └── exon_count.tsv
│   │   ├── <genotype-sample2>
│   │   └── ...
│   └── htseq_count_matrix
│       ├── count_matrix.<group_id>.csv
│       └── normalized_count_matrix.<group_id>.csv
```
- `diffexpr` contains the DE analysis output 
```
├── diffexpr
│   ├── design_table.<group_id>.xlsx
│   ├── deseq2
│   │   ├── [<fixed_descriptor>]<contrast_group1>.txt
│   │   ├── [<fixed_descriptor>]<contrast_group2>.txt
│   │   └──...
│   └── edger
│       ├── [<fixed_descriptor>]<contrast_group1>.txt
│       ├── [<fixed_descriptor>]<contrast_group2>.txt
│       └── ... 
```
- `report` contains the spreadsheets of quality assessment (QA), and relevant helper modules used to re-assess the sample quality
```
├── reports
│   ├── inefficient_mutation
│   │   ├── <genotype-sample_1>.bed
│   │   ├── [<genotype-sample_1>]<genotype>.svg
│   │   └── ...
│   └── sample_quality.<group_id>.xlsx
```