### 1. Make empty sub-directories and link `sequence` directory

```
mkdir -p {alignment/novoalign,expression/{htseq,htseq_count_matrix},diffexpr/{deseq2,edger},job_scripts/lookup_files,metadata,log,reports}
ln -s /scratch/mblab/mblab.shared/sequence ./
```

### 2. Get ready genome references
	
Obtain genome (`.fasta`/`.fa`), gene annotation (`.gtf`/`.gff`), and list of genes IDs (`gids`) for your strain of interest. For example, `H99.zip` contains the followings for C. neoformans (strain H99):

```
├── crNeoH99.fasta
├── crNeoH99.gtf
└── gids
```

### 3. Build index for the reference genome
	
Make sure the version of aligner used for genome indexing is consistent with that for read alignment. Check aligner manual for details.

```
cd <reference_genome>
ml novoalign/3.07.00
novoindex <genome>.nix <genome>.fasta 
```

### 4. Install Python packages
	
If not available, install `pandas`, `pysam`, `pyyaml`, `openpyxl` and `xlrd` as user (the first two are available on HTCF).

```
pip install --user <package_name>
```

### 5. Install R packages in R interactive session

```R
> source("https://bioconductor.org/biocLite.R")
> biocLite("DESeq2")
> biocLite("edgeR")
> biocLite("NOISeq")
```


### 6. [Optional] Build IGV genome file for automated IGV snapshot 
	
1. On your local computer, make a directory `$HOME/igv/<genome>`, and put in genome sequence (`.fasta`) and gene annotation (`.gtf/gff`).

2. Open IGV app, go to Genomes > Create .genome File, load the files as instructed, and save output at `$HOME/igv/genomes/`.

3. Copy three of your local IGV directories to the server at the respective location:  

i. `$HOME/igv/<genome>` (including an indexing file `.fasta.fai`) 

ii. `.genome` file (the IGV genome file)

iii. `user-defined-genomes.txt`. Open this file on the server, and check the correctness of the .genome file path in the 2nd column.

4. Go to the cluster IGV directory. Edit the following lines in file `$HOME/igv/prefs.properties`:

```
SAM.COLOR_BY=READ_STRAND
DEFINE_GENOME_INPUT_DIRECTORY_KEY=<your_cluster_home_dir>/igv/<genome>
DEFAULT_GENOME_KEY=<genome>
```
