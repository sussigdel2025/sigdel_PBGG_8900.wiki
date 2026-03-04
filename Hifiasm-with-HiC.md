1.Linking HiC data

```ln -s /scratch/ss70339/Rose_Genome_Assembly/Raw_data/Hi_C_data/subset_SRR29288224_1.fastq .```

```ln -s /scratch/ss70339/Rose_Genome_Assembly/Raw_data/Hi_C_data/subset_SRR29288224_2.fastq .```

``` ln -s /scratch/ss70339/Rose_Genome_Assembly/Raw_data/Pacbio_hifi_data/subset_SRR29286022.fastq .```


2. Genome assembly using Hifiasm with HiC

```

#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=HiC
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=4:00:00
#SBATCH --output=HiC.out
#SBATCH --error=HiC.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq -t 8 subset_SRR29286022.fastq

```


3. Converting GFA to FASTA


```awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.fasta```


4.Calculating Assembly Statistics 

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

module load BBMap/39.19-GCC-13.3.0

stats.sh in=Hifiasm_output_Hi-C.hic.p_ctg.fasta \
         > Hifiasm_output_Hi-C.hic.p_ctg.stats.txt```