### 1. Metadata files
	
Each metadata file contains experimental and sequencing information about each sample. 

**Mandatory columns**:

Column | Description
--- | ---
GENOTYPE | Genotype of each sample. The pipeline takes gene name as the deletion strain, and takes gene name appended with `_over` as overexpression. If more than one gene is perturbed, use delimiter `.`, e.g. `gene1.gene2` represents deletion of both gene1 and gene2 
REPLICATE | Replicate ID
INDUCTION | Date of induction experiment
LIBRARY | Date of library prep
INDEX | Sequencing index that is unique to a sample in a batch run, e.g. `CTGGTGG`
RUN_NUMBER | Run identifier number for associated batch

**Descriptors for the experimental designs**: <EXPERIMENT_DESCRIPTORS>. Those descriptors are flexible, for example:
	
Column | Description
--- | ---
TREATMENT | Sample treatment, e.g. growth condition, temperature 
TIME_POINT | Time after induction to acquire the sample

**QA metrics**, but are optional:
	
Column | Description
--- | ---
BA |
TAPESTATION |
SPIKIN_READS | Spik-in control reads
SAMPLE_READS | Total reads

### 2. Sample summary

Sample summary sheet contains the essential metadata and QA metric after running the pipeline. 

**Metadata columns**:

Column | Description
--- | ---
GENOTYPE, INDUCTION, LIBRARY, REPLICATE, INDEX, RUN_NUMBER, <EXPERIMENT_DESCRIPTORS> | As described in the metadata file
SAMPLE | Unique sample identifier in the entire sample repository
FILE | Reads file 
GROUP | Analysis group number

**QA columns** and **sample audits**:

Column | Description
--- | ---
ST_<QA_METRIC> | Status of each QC metric. 1 flags sample with a problem of the corresponding QA. 
AUTO_AUDIT, MANUAL_AUDIT, USER, NOTES | Sample audit. See QA columns of sample quality file for details.


### 3. Sample quality

**Metadata columns**:

Column | Description
--- | ---
GENOTYPE, REPLICATE, SAMPLE | As described above

**QA columns**:

Column | Description
--- | ---
TOTAL_READS | Total read count. A low read count will be flagged.
ALIGN_PCT | Ppercentage of uniquely aligned reads. A low alignment percentage will be flagged.
MUT_FOW | Efficiency of gene perturbation. The value is the ratio of the mutant gene' expression level in a mutant sample over the same gene's expression level in the control sample(s). In the case of multiple mutants, the values are in the same order as the `GENOTYPE` and delimited by ",". A large ratio for knockout mutant or a small ratio for over-expression will be flagged.
<MARKER_FOM> | If available, efficiency of the drug-marker insertion to the knockout gene. The value is the ratio of marker's expression level in a mutant sample over the median of the marker's expression levels in all mutant samples (that use the same marker). Any value deviates much from 1 will be flagged.
<COV_MED_REPIDs> | Concordance of each combination of replicates, e.g. if you have replicates 1,2,3, concordances of all combinations `COV_MED_REP123`, `COV_MED_REP12`, `COV_MED_REP13`, `COV_MED_REP23` are considered. We first calculate Coefficient of variation (CoV) of each gene among the replicates, and then, use the median of CoVs to reflect the concordance. 
STATUS | Summarized QA metrics (in bit format) according to qc_config.yaml into a single value.

**Sample audits**:

Column | Description
--- | ---
AUTO_AUDIT | Automated audition by the pipeline. Samples with `AUTO_AUDIT` of 1 are problematic.
MANUAL_AUDIT | Human review is required for the problematic samples. Set `MANUAL_AUDIT` to 0 if the sample is usable for downstream analysis.
USER | Name of the reviewer.
NOTES | Record the reasoning to include or exclude the problematic samples.

### 4. Design table

**Metadata columns**:

Column | Description
--- | ---
GENOTYPE, REPLICATE, SAMPLE |
<EXPERIMENT_DESCRIPTORS> | Descriptor for your experimental design as input in Metadata file. 

**Design table columns**, i.e. subgrouping samples for DE anlaysis. Each of those columns are named in the following fashion:

`[DESCRIPTOR_1:VALUE_1-DESCRIPTOR_2:...-DESCRIPTOR_m:VALUE_m]DESCRIPTOR_n:VALUE_n1-VALUE_n2`

More specifically, any values with the corresponding descriptors in `[]` are the controlled conditions, and `VALUE_n1` vs `VALUE_n2` are the sample subsets to be compared as described as `DESCRIPTOR_n`. For example, `[TREATMENT:37C-TIME_POINT:90m]GENOTYPE:gene1-gene2` standards for comparsing two sample subset with different genotypes `gene1` and `gene2`, while all other experiment conditions are controlled at growth temperature of 37C and acquiring sample 90 minutes after induction. 

To make your own design subgroup, create a column name as described above, and put 0s and 1s for the respective sample subsets to be compared. 