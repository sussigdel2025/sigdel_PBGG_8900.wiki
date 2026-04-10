module purge
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar 
AddOrReplaceReadGroups \
I=mapped_SRR7774156_sorted.bam \
O=Final_SRR7774156_sorted_read_groups.bam \
RGSM=SRR7774156 \
RGLB=SRR7774156 \
RGPL=illumina \
RGPU=@SRR7774156.1


``````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=gatk
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=1:00:00
#SBATCH --output=gatk.out
#SBATCH --error=gatk.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk MarkDuplicatesSpark -I Final_SRR7774156_sorted_read_groups.bam -M Final_SRR7774156_metrics_dup.txt -O Final_SRR7774156_sorted_dup_reads.bam

# Index your bam file
samtools index Final_SRR7774156_sorted_dup_reads.bam
``````



``````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=gatk
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=1:00:00
#SBATCH --output=gatk.out
#SBATCH --error=gatk.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL


module purge
ml picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics R= Tcacao_523_v2.Chrom.0.fa INPUT=Final_SRR7774156_sorted_dup_reads.bam OUTPUT=Final_SRR7774156_Alignment_metrics.txt
``````

``````
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=5:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL


module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.21-GCC-13.3.0

# Prepare Reference for GATK
gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

# Call variant for base callibaration
gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        -O Final_SRR7774156_Variant_raw.vcf
``````