```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=syri
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=syri.out
#SBATCH --error=syri.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
```
```
# H is the height of the picture or plot 
# W is the width and #d is the dpi for resolution
#here the modules are unloaded simultaneously so that there will be no problem with loading the module 

```