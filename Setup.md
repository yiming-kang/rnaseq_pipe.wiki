### 1. Download repo
To get started, let's clone this repo to your work station.

```
git clone https://github.com/yiming-kang/rnaseq_pipe.git
```

### 2. Set up sub-directories
Create the project directory hierarchy:

```
mkdir -p {alignment/novoalign,expression/{htseq,htseq_count_matrix},diffexpr/{deseq2,edger},job_scripts/lookup_files,metadata,log,reports}
ln -s /scratch/mblab/mblab.shared/sequence ./
```

### 3. Get ready genome references
	
Obtain genome (`.fasta`/`.fa`), gene annotation (`.gtf`/`.gff`), and list of genes IDs (`gids`) for your strain of interest. Make a directory called `<reference_genome>` and dump genomic data files into this directory. `genome_files/` contains genomes of S. cerevisiae and C. neoformans. For example, the following data for C. neoformans (strain H99) is zipped into `H99.zip`:

```
├── crNeoH99.fasta
├── crNeoH99.gtf
└── gids
```

### 4. Build index for the reference genome
	
Index the reference genome allows efficient and fast process in reads alignment. Use the indexing tool from the aligner to assure compatibility. Here, we choose to use novoalign ([ref](http://www.novocraft.com/documentation/novoalign-2/novoalign-reference-manual/)). Check aligner manual for details. 

```
cd <reference_genome>
ml novoalign/3.07.00
novoindex <genome>.nix <genome>.fasta 
```

### 5. Install Python packages
	
`pandas`, `pysam`, `pyyaml`, `openpyxl` and `xlrd` are required Python packages. First check their availability on the cluster; then install, if unavailable.

```
module avail <package_name>
pip install --user <package_name>
```

### 6. Install R packages
Start an SLURM interactive session by requesting 10G memory, and open an R interactive session:

```
srun -n 1 -J interactive -p interactive --mem=10G --pty /bin/bash -l
module load R/3.2.1
R
```

Install the following R BioConductor packages `DESeq2`, `edgeR`, and `NOISeq`:

```R
> source("https://bioconductor.org/biocLite.R")
> biocLite("DESeq2")
> biocLite("edgeR")
> biocLite("NOISeq")
```

### 7. [Optional] Build IGV genome file for automated IGV snapshot 
	
#### 1. On your laptop:

i. Make a directory `$HOME/igv/<genome>`, and put in genome sequence (`.fasta`) and gene annotation (`.gtf/gff`).

ii. Open IGV app, go to Genomes > Create .genome File, load the files as instructed, and save output at `$HOME/igv/genomes/`.

iii. Copy the IGV directory `$HOME/igv/` from your laptop to `$HOME/igv/` on cluster.

#### 2. On the cluster:

i. Open file `user-defined-genomes.txt` on the cluster, and check the correctness of the .genome file path in the 2nd column.

ii. Go to the IGV directory on cluster. Edit the following lines in file `$HOME/igv/prefs.properties`:

```
SAM.COLOR_BY=READ_STRAND
DEFINE_GENOME_INPUT_DIRECTORY_KEY=<Full_path_to_igv>/<genome>
DEFAULT_GENOME_KEY=<genome>
```
