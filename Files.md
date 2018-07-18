### 1. Metadata files
	
Each metadata file records the information of specific experiment and sequencing run associated to each sample. 

Column | Description
--- | ---
GENOTYPE | Genotype of each sample. The pipeline takes gene name as the deletion strain, and takes gene name appended with `_over` as over-expression. If multiple genes are perturbed in the same sample, use delimiter `.`, e.g. `gene1.gene2` represents deletion of both gene1 and gene2.
REPLICATE | Replicate ID.
INDUCTION | Date of induction experiment.
LIBRARY | Date of library preparation.
INDEX | Sequencing index that is unique to each sample with a batch, e.g. `CTGGTGG`.
RUN_NUMBER | Run identification number of a batch. INDEX and RUN_NUMBER works together for locating the fastq file of a sample.
<EXPERIMENT_DESCRIPTORS> | Those are flexible columns that allow you to specify as many descriptions of your experiment design as you may need. By default, the descriptors are TREATMENT and TIME_POINT. If you have a different set of descriptors, makes arbitrary number of columns, e.g. TIME_POINT,GROWTH_MEDIA,OXYGEN_LEVEL.
BA, TAPESTATION | [Optional] Bioanalyzer and TapeStation traces reflect the concentration of RNAs (nM).
SPIKIN_READS | [Optional] Spik-in control reads.
SAMPLE_READS | [Optional] Total reads of the full sequencing run.

### 2. Sample summary

Sample summary sheet is the central repository for tracking the samples, experiment annotation, and QC status as they are processed through this pipeline.

Column | Description
--- | ---
GENOTYPE, INDUCTION, LIBRARY, REPLICATE, INDEX, RUN_NUMBER, <EXPERIMENT_DESCRIPTORS> | See above [metadata file](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#1-metadata-files).
SAMPLE | Unique sample identifier in the entire sample repository.
FILE | Path of the fastq files.
GROUP | Grouping identifier, only used for batch processing samples up to the QA step. Any analysis after QA does not require this group identifier.
ST_<QA_METRIC> | QA status. Value 1 indicates a problem spotted based on the QA metric. 
AUTO_AUDIT, MANUAL_AUDIT, USER, NOTES | Sample audit. See QA columns of [sample quality file](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#3-sample-quality) for details.


### 3. Sample quality

Sample quality sheet is output by QA step. It records QA metrics and audit. Manual review is required to update the audit before proceeding downstream analysis.

Column | Description
--- | ---
GENOTYPE, REPLICATE, SAMPLE | See above [sample summary sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#2-sample-summary).
TOTAL_READS | Total read count. A low read count will be flagged.
ALIGN_PCT | Ppercentage of uniquely aligned reads. A low alignment percentage will be flagged.
MUT_FOW | Efficiency of gene perturbation. The value is the ratio of the mutant gene' expression level in a mutant sample over the same gene's expression level in the control sample(s). In the case of multiple mutants, the values are in the same order as the `GENOTYPE` and delimited by ",". A large ratio for knockout mutant or a small ratio for over-expression will be flagged.
<MARKER_FOM> | If available, efficiency of the drug-marker insertion to the knockout gene. The value is the ratio of marker's expression level in a mutant sample over the median of the marker's expression levels in all mutant samples (that use the same marker). Any value deviates much from 1 will be flagged.
<COV_MED_REPIDs> | Concordance of each combination of replicates, e.g. if you have replicates 1,2,3, concordances of all combinations `COV_MED_REP123`, `COV_MED_REP12`, `COV_MED_REP13`, `COV_MED_REP23` are considered. We first calculate Coefficient of variation (CoV) of each gene among the replicates, and then, use the median of CoVs to reflect the concordance. 
STATUS | Summarized QA metrics (in bit format) according to `qc_config.yaml` into a single value.
AUTO_AUDIT | Automated audit. Value 1 indicates a problem spotted based on the QA metric.
MANUAL_AUDIT | Manual review is required for the samples flagged in AUTO_AUDIT. Set MANUAL_AUDIT to 0 if the sample is usable for downstream analysis.
USER | Name of the reviewer.
NOTES | Note the reason to accept or reject the AUTO_AUDIT.

### 4. Design table

Design table records the sample contrast group for running differential expression analysis. 

Column | Description
--- | ---
GENOTYPE, REPLICATE, SAMPLE, <EXPERIMENT_DESCRIPTORS> | See above [sample summary sheet](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files#2-sample-summary).
<CONTRAST_GROUP> | The column name should be in this format: `[DESCRIPTOR_1:VALUE_1-DESCRIPTOR_2:...-DESCRIPTOR_m:VALUE_m]DESCRIPTOR_n:VALUE_n1-VALUE_n2`. More specifically, any values with the corresponding descriptors in `[]` are the controlled conditions, and `VALUE_n1` vs `VALUE_n2` are the sample subsets to be compared as described as `DESCRIPTOR_n`. For example, `[TREATMENT:37C-TIME_POINT:90m]GENOTYPE:gene1-gene2` standards for comparing two sample subset with different genotypes `gene1` and `gene2`, while all other experiment conditions are controlled at growth temperature of 37C and acquiring sample 90 minutes after induction. To make your own contrast group, create a column name as described above, and put 0s and 1s for the respective sample subsets to be compared. 