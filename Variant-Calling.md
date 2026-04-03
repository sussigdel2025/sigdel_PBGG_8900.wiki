First I ran FastQC which is similar to last time then after seeing the FASTQ report I used cutadapt to trim 10 10 sequences from both end by using this code 

```
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 10,10 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774170_1.fastq  SRR7774156_2.fastq
``` 
then I downloaded the reference genome of chocolate from phytozome using the following code 

```
curl --cookie jgi_session=/api/sessions/352f40fe144332f9e174f58af6f81f72 --output download.20260403.170144.zip -d "{\"ids\":{\"Phytozome-523\":{\"file_ids\":[\"5cf92243ee2d26b76f024771\"],\"top_hit\":\"5cf92240ee2d26b76f024769\"}},\"api_version\":\"2\"}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/
```
Indexing fo the reference genome where I used BWA and Samtools 

```
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Tcacao_523_v2.Chrom.0.fa
```

Then I wrote batch script for mapping 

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
module load BWA/0.7.18-GCCcore-13.3.0
module load SAMtools/1.21-GCC-13.3.0

bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774170_sorted.bam
```