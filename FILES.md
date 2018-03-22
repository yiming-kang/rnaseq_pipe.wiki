### FILES

1. #### Metadata files
	
	Each metadata file contains experimental and sequencing information about each sample. 

	Mandatory columns:

	* GENOTYPE: Genotype of each sample. The pipeline takes gene name as the deletion strain, and takes gene name appended with `_over` as overexpression. If more than one gene is perturbed, use delimiter `.`, e.g. `gene1.gene2` represents deletion of both gene1 and gene2 
	* REPLICATE: Replicate ID
	* INDUCTION: Date of induction experiment
	* LIBRARY: Date of library prep
	* INDEX: Sequencing index that is unique to a sample in a batch run, e.g. `CTGGTGG`
	* RUN_NUMBER: Run identifier number for associated batch

	Descriptors for the experimental designs: <EXPERIMENT_DESCRIPTORS>. Those descriptors are flexible, for example:
	
	* TREATMENT: Sample treatment, e.g. growth condition, temperature 
	* TIME_POINT: Time after induction to acquire the sample

	QA metrics, but are optional:
	
	* BA
	* TAPESTATION
	* SPIKIN_READS: Spik-in control reads
	* SAMPLE_READS: Total reads

2. #### Sample summary

	Sample summary sheet contains the essential metadata and QA metric after running the pipeline. 

	Metadata columns:

	* GENOTYPE, INDUCTION, LIBRARY, REPLICATE, INDEX, RUN_NUMBER, <EXPERIMENT_DESCRIPTORS>
	* SAMPLE: Unique sample identifier in the entire sample repository
	* FILE: Reads file 
	* GROUP: Analysis group number

	QA columns and sample audits:

	* ST_<QA_METRIC>: Status of each QC metric. 1 indicates the sample DOES NOT flags a problem of the corresponding QA. 
	* AUTO_AUDIT, MANUAL_AUDIT, USER, NOTES record audit (including human decision).


3. #### Sample quality

	Metada columns:

	* GENOTYPE, REPLICATE, SAMPLE

	QA columns:

	* TOTAL_READS: Total read count
	* COMPLEXITY: Percentage of uniquely aligned reads
	* MUT_FOW: Efficiency of gene perturbation
	* <MARKER_FOM>: Efficiency of the replaced drug-marker gene
	* <COV_MED_REPIDs>: Replicate concordance of each combination of replicates, e.g. if you have replicates 1,2,3, there will be COV_MED_REP123, COV_MED_REP12, COV_MED_REP13, COV_MED_REP23. 
	* STATUS: Status score to summarize QA metrics according to `qc_config.yaml`

	Sample audits:

	* AUTO_AUDIT: Auto-generated audit. 1 indicates that the sample DOES NOT pass QA (the tolerance level of rejecting a sample can be adjusted by setting `--auto_audit_threshold` of `assess_quality.py`).
	* MANUAL_AUDIT: Manual audit. Review the QA columns and IGV snapshots for the samples with AUTO_AUDIT of 1. Set MANUAL_AUDIT of 0 if you decide to rescue the sample.
	* USER: Put your name for the rescued sample
	* NOTE: Put your reason of rescue

4. #### Design table

	Metadata columns:

	* GENOTYPE, REPLICATE, SAMPLE
	* <EXPERIMENT_DESCRIPTORS>: Descriptor for your experimental design as input in Metadata file. 

	Design table columns, i.e. subgrouping samples for DE anlaysis. Each of those columns are named in the following fashion:

	`[DESCRIPTOR_1:VALUE_1-DESCRIPTOR_2:...-DESCRIPTOR_m:VALUE_m]DESCRIPTOR_n:VALUE_n1-VALUE_n2`

	More specifically, any values with the corresponding descriptors in `[]` are the controlled conditions, and `VALUE_n1` vs `VALUE_n2` are the sample subsets to be compared as described as `DESCRIPTOR_n`. For example, `[TREATMENT:37C-TIME_POINT:90m]GENOTYPE:gene1-gene2` standards for comparsing two sample subset with different genotypes `gene1` and `gene2`, while all other experiment conditions are controlled at growth temperature of 37C and acquiring sample 90 minutes after induction. To make your own design subgroup, create a column name as described above, and put 0s and 1s for the respective sample subsets to be compared. 