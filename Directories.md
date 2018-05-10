### Directory hierarchy

```
├── alignment
│   └── novoalign
│       ├── <genotype-sample_1>
│       │   ├── aligned_reads_sorted.bam
│       │   ├── novoalign.log
│       │   └── novosort.log
│       ├── <genotype-sample_2>
│       │   └── ...
│       ├── <genotype-sample_3>
│       │   └── ...
│       └── ...
├── diffexpr
│   ├── deseq2
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_1>.txt
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_2>.txt
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_3>.txt
│   │   └──...
│   └── edger
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_1>.txt
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_2>.txt
│   │   ├── [<fixed_descriptor>]<descriptor_for_constrast_3>.txt
│   │   └── ...
│   └── design_table.<group_id>.xlsx
├── expression
│   ├── htseq
│   │   ├── <genotype-sample_1>
│   │   │   ├── cds_count.tsv
│   │   │   └── exon_count.tsv
│   │   ├── <genotype-sample_2>
│   │   │   ├── ...
│   │   ├── <genotype-sample_3>
│   │   │   ├── ...
│   │   └── ...
│   └── htseq_count_matrix
│       ├── cds_count_matrix.<group_id>.csv
│       ├── exon_count_matrix.<group_id>.csv
│       ├── normalized_cds_count_matrix.<group_id>.csv
│       └── normalized_exon_count_matrix.<group_id>.csv
├── <genome>
│   ├── <genome>.fasta
│   ├── <genome>.fasta.fai
│   ├── <genome>.gtf/gff
│   ├── <genome>.nix
│   └── <gene_list>
├── job_scripts
│   ├── lookup_files
│   ├── igv_snapshot_<group_id>.sbatch
│   └── readsproc_<group_id>.sbatch
├── log
├── metadata
│   ├── <metadata_file_1>.xlsx
│   ├── <metadata_file_2>.xlsx
│   ├── <metadata_file_3>.xlsx
│   ├── ...
│   └── sample_summary.xlsx
├── reports
│   ├── inefficient_mutation
│   │   ├── <genotype-sample_1>.bed
│   │   ├── [<genotype-sample_1>]<genotype>.svg
│   │   ├── <genotype-sample_2>.bed
│   │   ├── [<genotype-sample_2>]<genotype>.svg
│   │   └── ...
│   └── sample_quality.<group_id>.xlsx
├── sequence
│   ├── run_<#>_samples
│   │   ├── <read_file_1>.fastq[.gz]
│   │   ├── <read_file_2>.fastq[.gz]
│   │   ├── <read_file_3>.fastq[.gz]
│   │   └── ...
│   ├── run_<#>_samples
│   │   └── ...
│   └── ...
└── tools
    ├── qc_config.yaml
    ├── <python_code>
    └── <r_code>
```