This is the core process for analyzing RNA-seq data, from fastq file to per-gene read count. Script [rnaseq_pipe_wrapper.py](https://github.com/yiming-kang/rnaseq_pipe/blob/master/tools/rnaseq_pipe_wrapper.py) includes the following major steps:
1. Generate default variables (if not specified) from command line arguments;
2. Parse fastq files from a directory into a list, and store it as a lookup file;
3. Create sbatch job script named mblab_rnaseq.sbatch; 
4. Submit the job script, which automatically queries the lookup file for sample level parallelization.

### Basic usage
To run, simply enter
```
python3 rnaseq_pipe_wrapper.py -f <Directory_path_to_fastqs> -i <Genome_index_file> -s <Strandness>
```

For the example of working with fastq files in yeast (S288C):
```
python3 rnaseq_pipe_wrapper.py -f sequence/run_4019_samples/ -i S288C/S288C_R64.nix -s reversed [--align_only]
```
where genome file can be found [here](https://github.com/yiming-kang/rnaseq_pipe/blob/master/genome_files/S288C.zip). Set `--align_only` for DNA sequencing.

### Detailed usage
For help, do `python3 rnaseq_pipe_wrapper.py -h`.
```
usage: rnaseq_pipe_wrapper.py [-h] -f FASTQ_PATH -i GENOME_INDEX_FILE -s
                              STRANDNESS
                              [--gene_annotation_file GENE_ANNOTATION_FILE]
                              [--annotation_feature_type ANNOTATION_FEATURE_TYPE]
                              [--output_path OUTPUT_PATH]
                              [--user_email USER_EMAIL] [--align_only]

This script generates sbatch script and submits sbatch job.

optional arguments:
  -h, --help            show this help message and exit
  -f FASTQ_PATH, --fastq_path FASTQ_PATH
                        [Required] Directory path of fastq files of type:
                        ['fastq.gz', 'fq.gz']
  -i GENOME_INDEX_FILE, --genome_index_file GENOME_INDEX_FILE
                        [Required] File path of genome index. This is specific
                        to the aligner.
  -s STRANDNESS, --strandness STRANDNESS
                        [Required] Specify 'yes', 'no', or 'reverse'. For NEB
                        kit, use 'reverse'.
  --gene_annotation_file GENE_ANNOTATION_FILE
                        [Optional] File path of gene annotation. By default
                        (if not specified), it will look for .gff or .gtf file
                        in the same directory and has same filename as genome
                        index file.
  --annotation_feature_type ANNOTATION_FEATURE_TYPE
                        [Optional] Feature type to use for reads counting. By
                        default (if not specified), it will use this
                        dictionary {'gff': 'gene', 'gtf': 'CDS'} based on the
                        annotation file type.
  --output_path OUTPUT_PATH
                        [Optional] Directory path of output data. By default
                        (if not specified), it will write output files in the
                        same directory as the input fastq files.
  --user_email USER_EMAIL
                        [Optional] Email for job status notification.
  --align_only          [Optional] Set this flag to only align reads.
```