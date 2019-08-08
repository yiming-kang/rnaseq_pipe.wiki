### Table of Contents
1. [Data preparation and pre-alignment QC](#1-data-preparation-and-pre-alignment-qc)
2. [Reads alignment and gene expression quantification](#2-reads-alignment-and-gene-expression-quantification)
3. [Normalize count matrix](#3-normalize-count-matrix)
4. [Quality assessment](#4-quality-assessment)
5. [Differential expression](#5-differential-expression)
***


### 1. Data preparation and pre-alignment QC
	
i. Make a subdirectory `sequence/run_<#>_samples/` for the batch. Make soft link or copy the reads files to it. Both zipped `*.gz` or unzipped fastq reads files are acceptable.

ii. **[Optional]** Update the thresholds for sample QC in configure file `tools/qc_config.yaml`.

iii. This module uses [metadata sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#1-metadata-files) to sift low-quality sample before alignment and update [sample summary sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#2-sample-summary). Its output sample summary sheet is the central repository for tracking the samples, experiment annotation, and QC status as they are processed through this pipeline.

Argument `-g` asks you to name an identifier for the samples that you want to analyze together. For example, you may group the samples from the same sequencing batch, or group the samples that are at the same time point. The grouping is only used for batch processing samples up to the QA step. Any analysis after QA does not require this group identifier. 

Option `--condition_descriptors` allows you to specify as many descriptions of your experiment design as you may need. By default, the descriptors are `TREATMENT` and `TIME_POINT`. If you have a different set of descriptors, use this format `--condition_descriptors xxx,yyy,...`, e.g. `--condition_descriptors TIME_POINT,GROWTH_MEDIA,OXYGEN_LEVEL`.

```
python tools/prepare_samples.py -s metadata/sample_summary.xlsx -m metadata/<metadata>.xlsx -g <groupID> [--condition_descriptors xxx,yyy,...]
```

***

### 2. Reads alignment and gene expression quantification

This is the computation heavy (bottleneck) module. So we build the SLURM job script and submit it for distributed processing. Each job requires 8 CPUs and 24GB of memory. It allows 32 jobs at maximum running in parallel, depending on the available resources (e.g. CPUs and memories). 

If strand-specific or non-strand-specific library prep protocol is know, use argument `--stranded` and choose from `yes`,`no`,`reverse` (default to `no`) for HTSeq reads count. **Brent lab's current protocol uses a NEB library prep kit, so set it to `reverse`**. 

You may also opt to receive email notification of the failure/completion status.
	
```
python tools/build_reads_processing.py -s metadata/sample_summary.xlsx -g <groupID> -i <genome>.nix -r <gene_annotation>.gtf --stranded <yes/no/reverse> -o job_scripts/<readsproc_job>.sbatch [--mail_user <email_address>]
sbatch job_scripts/<readsproc_job>.sbatch
```

***

### 3. Normalize count matrix

This module first compiles read counts from all samples in the same analysis group into a count matrix. Then it uses DESeq2 normalization method that estimates a size factor of each sample to normalize the count matrix. 

Read counts are processed depending on the annotated feature types (e.g. CDS, exon) available in gtf/gff file. The usage of the different feature types is: (1) CDS-based read counts for sample QA, e.g. assessing efficiency of gene mutation; (2) exon-based read counts for DE analysis. By default, CDS is required. If other features other than CDS will be used, set optional argument as `--feature_types CDS,exon` for example.
	
```
python tools/prep_htseq_counts.py -i job_scripts/lookup_files/group_<groupID>.expr.txt -o expression/htseq_count_matrix/<annot_type>_count_matrix.group_<groupID>.csv -l <gene_list> --feature_types <feature_types>
Rscript tools/normalize_counts.r -i expression/htseq_count_matrix/<annot_type>_count_matrix.group_<groupID>.csv -o expression/htseq_count_matrix/normalized_<annot_type>_count_matrix.group_<groupID>.csv
```

***

### 4. Quality assessment

#### i. Assess the quality of each sample 

This module assesses sample quality and produces a [sample quality sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#3-sample-quality). The status (in bit form) summarizes the overall quality of each sample. The encoding of the corresponding metric is stored in `tools/qc_config.yaml`. `<markger_genes>` should be "," delimited if more than one marker is used

Use option `--condition_descriptors` to specify your experiment design as you previously did in [Data preparation](#1-data-preparation-and-pre-alignment-qc). Set flag `--descriptors_specific_fow` to find the wildtype samples that match the condition descriptors of the mutant sample when calcualting the fold change over wildtype (FOW).
	
```
python tools/assess_quality.py -s metadata/sample_summary.xlsx -g <groupID> -r <max_replicate_#> -w <wildtype> -l <gene_list> -m <marker_genes> -c expression/htseq_count_matrix/normalized_<annot_type>_count_matrix.group_<groupID>.csv -o reports/sample_quality.group_<groupID>.xlsx [--condition_descriptors xxx,yyy,... --descriptors_specific_fow]
```

Now, review the QA metrics in the [sample quality sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#3-sample-quality). 

* `TOTAL_READS` is the total read count. A low read count will be flagged.
* `ALIGN_PCT` is the percentage of uniquely aligned reads. A low alignment percentage will be flagged.
* `MUT_FOW` indicates the efficiency of gene perturbation. The value is the ratio of the mutant gene' expression level in a mutant sample over the same gene's expression level in the control sample(s). In the case of multiple mutants, the values are in the same order as the `GENOTYPE` and delimited by ",". A large ratio for knockout mutant or a small ratio for over-expression will be flagged.
* `<MARKER_FOM>`, if available, indicates the efficiency of the drug-marker insertion to the knockout gene. The value is the ratio of marker's expression level in a mutant sample over the median of the marker's expression levels in all mutant samples (that use the same marker). Any value deviates much from 1 will be flagged.
* `<COV_MED_REPIDs>` indicates the concordance of each combination of replicates, e.g. if you have replicates 1,2,3, concordances of all combinations `COV_MED_REP123`, `COV_MED_REP12`, `COV_MED_REP13`, `COV_MED_REP23` are considered. We first calculate Coefficient of variation (CoV) of each gene among the replicates, and then, use the median of CoVs to reflect the concordance.
* `STATUS` summarizes QA metrics (in bit format) according to qc_config.yaml into a single value.

If there are samples with inefficiently gene mutation (column `MUT_FOW`), run  **step iv** in this section to visualize IGV snapshots.

#### ii. Manually audit sample quality 
	
Review the [sample quality file](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#3-sample-quality) `reports/sample_quality.group_<groupID>.xlsx`. If you decide to rescue the sample, record 0 in column MANUAL_AUDIT for the corresponding sample, put your name in USER and your reason of the rescue decision; otherwise, record 1 to accept the issue spotted by auto audit.

#### iii. Update audit of sample summary

The sample summary sheet is updated based on the reviewed QA audit. 

```
python tools/update_audit.py -q reports/sample_quality.group_<groupID>.xlsx -g <groupID> -s metadata/sample_summary.xlsx 
```

#### iv. [Optional] Assess the efficiency of gene perturbation
	
Make automated IGV snapshot of the problematic mutant and marker genes. The output snapshot is titled `[<sample>]<gene_mutant>`. Two snapshots will be made for double mutant, and so forth. 

Optional arguments `--igv_flank` allows a custom flanking region to both sides of the gene (default 500 bp). `--snapshot_format` determines the image format of output snapshot. svg is recommend for high-res figure.

```
ml pysam/0.11.0
python tools/build_igv_snapshot.py -g <groupID> -q reports/sample_quality.group_<groupID>.xlsx -a <gene_annotation>.gtf -gm <genome> -w <wildtype> -o reports/inefficient_mutation.group_<groupID>/ [--igv_flank <flanking_region> --snapshot_format [png/svg]]
sbatch job_scripts/igv_snapshot.sbatch
```

#### v. [Optional] Query expression matrix

Zoom in to the sub- expression matrix. It makes queries on metadata features and genes of interest from the user, and prints the output sub-matrix (which can be optionally saved to a csv file).

```
python tools/query_expr_matrix.py -s metadata/sample_summary.xlsx -e expression/htseq_count_matrix/<normalized_expr_matrix>.csv [--condition_descriptors xxx,yyy,... -o <output_expr_matrix>.csv] 
```

#### vi. [Optional] Make saturation plots for samples grouped by genotype
	
Each output plot titled `[genotype].png` contains all replicates/samples belonging to the same genotype. `-k` is the stringency to detect features with > k counts.

```
Rscript tools/make_saturation_curve.r -i <count_matrix>.csv -k 0 -o reports/saturation_curves.group_<groupID>/
```

***

### 5. Differential expression  
	
This module run differential expression (DE) analysis of each sample contrast group in your [design table](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#4-design-table). First, build the design table by running the following code or make your the design table for your own purpose.
```
python tools/prepare_de_table.py -s metadata/sample_summary.xlsx -g <groupID> -d diffexpr/design_table.group_<groupID>.xlsx -w <wildtype> [--condition_descriptors xxx,yyy,...]
```

Then, run the analysis script. The available `<de_module>` are `deseq2` and `edger`, which are both count-based DE tools. The analysis will run on samples sifted by the combined AUTO_AUDIT and MANUAL_AUDIT in QA, if at least one sample is usable in both sub-groups, e.g. in comparison of single mutant to wildtype, we need both mutant and wildtype sub-groups have at least one sample.

```
Rscript tools/run_DE.r -m <de_module> -d diffexpr/design_table.group_<groupID>.xlsx -q metadata/sample_summary.xlsx -c expression/htseq_count_matrix/<annot_type>_count_matrix.group_<groupID>.csv -o diffexpr/<de_module>/group_<groupID>/
```
