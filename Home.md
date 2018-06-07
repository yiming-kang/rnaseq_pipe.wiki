## About This Pipeline

This RNA-seq analysis pipeline is designed for processing data generated from (TF-encoding) gene perturbation, time series, and multiple level treatment experiments. The pipeline aim at minimizing human effort in metadata maintenance, sample quality assessment and DE design, while maximizing the versatility in handling complex experiment design. As illustrated, it streamlines as the followings:

1. Assess pre-alignment sample quality 
2. Align reads to the reference genome
3. Quantify transcriptomic expression levels
4. Assess post-alignment sample quality 
5. Audit each sample and update human decision on the quality check 
6. Analyze differentially expressed (DE) genes

The optional modules provide more thorough quality check and help guide future experimental design. 

## User Manual

1. #### [System Requirement](https://github.com/yiming-kang/rnaseq_pipe/wiki/Requirement) -- System and software requirements to run this piepline
2. #### [Setup Guide](https://github.com/yiming-kang/rnaseq_pipe/wiki/Setup) -- One time setup of the files and softwares to be used 
3. #### [Module Usage](https://github.com/yiming-kang/rnaseq_pipe/wiki/Usage) -- Instruction of how to run the analysis modules
4. #### [File Description](https://github.com/yiming-kang/rnaseq_pipe/wiki/Files) -- Detailed description of the major data files
5. #### [Directory Hierarchy](https://github.com/yiming-kang/rnaseq_pipe/wiki/Directories) -- Dissection of the directory/file structure

## Workflow Illustration

![RNA-seq Pipeline](https://github.com/yiming-kang/rnaseq_pipe/blob/master/pipeline.png)

