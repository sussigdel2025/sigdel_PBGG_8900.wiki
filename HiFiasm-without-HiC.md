1. Creating the soft link: Instead of copying large sequqncing file, a symbolic link is created to reference the original data location 

```ln -s /scratch/ss70339/Rose_Genome_Assembly/Raw_data/Pacbio_hifi_data/subset_SRR29286022.fastq .```
here ```ln -s``` creates a symbolic link to a file ```/scratch......../..fastq``` path to the original sequencing data ```.``` the link is created in the current working directory. 

2. Genome Assembly using Hifiasm without HiC 

```#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasm
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasm.out
#SBATCH --error=hifiasm.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m -t 8 subset_SRR29286022.fastq```

here ```-o Hifiasm_output``` prefix for all output files 
```--hg-size 50m``` estimated genome size (50Mb)
```subset_SRR29286022.fastq``` PacBio HiFi sequencing reads

3. Converting GFA to FASTA 

```awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta```

```awk``` is a  text processing tool 
```/^S/``` select lines  starting with S (sequence line in GFA)
```print ">"$2``` create FASTA header
````print $3```` print nucleotide sequence 
```>``` redirect output to new file 


4. Calculating Assembly Statistics  

```#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=hifiasmstat
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=hifiasmstat.out
#SBATCH --error=hifiasmstat.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt```

``stats.sh`` computes assembly statistics 
```Hifiasm_output.bp.p_ctg.fasta``` input assembly file 
````>```` saves output to file 