#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=1:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants -R Tcacao_523_v2.Chrom.0.fa -V Final_SRR7774156_Variant_raw.vcf -select-type SNP -O Final_SRR7774156_SNP_raw.vcf


/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants -R Tcacao_523_v2.Chrom.0.fa -V Final_SRR7774156_Variant_raw.vcf -select-type INDEL -O Final_SRR7774156_INDEL_raw.vcf

#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=1:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Extract SNPs
gatk SelectVariants \
   -R Tcacao_523_v2.Chrom.0.fa \
   -V Final_SRR7774156_Variant_raw.vcf \
   --select-type-to-include SNP \
   -O Final_SRR7774156_SNP_raw.vcf

# Extract INDELs
gatk SelectVariants \
   -R Tcacao_523_v2.Chrom.0.fa \
   -V Final_SRR7774156_Variant_raw.vcf \
   --select-type-to-include INDEL \
   -O Final_SRR7774156_INDEL_raw.vcf


```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=variantcalling
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=24G
#SBATCH --time=1:00:00
#SBATCH --output=variantcalling.out
#SBATCH --error=variantcalling.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module purge
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk BaseRecalibrator \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        --known-sites SRR7774156_BR_SNP_filtered.vcf \
        --known-sites SRR7774156_BR_Indel_filtered.vcf \
        -O Final_SRR7774156_Recalibration_data.table

```