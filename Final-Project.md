```
Final Exam 2026
PBGG 8900: Emerging Topics
Perform variant calling on the dataset and write a report about it.
(50 points)
Email me the final report by Monday (May 4th 2026), 5:00
pm. (One person from a group can email the final project)
Dataset: Sweetgum GBS data (Single-end)
Location: /work/pbgg8900/instructor_data/Final_Exam_Data_PBGG8900
Report: 3-5 pages, include the codes you used to generate the variants.
Write the detailed report on your analysis and the results you got.
Genome to be used for the process:
https://www.nature.com/articles/s41597-024-03924-7
Extra credit options:
 Perform any of the following on your variant data: Population structure
or PCA or Phylogenetic tree.
 Complete the review of this class (PBGG8900
```

I first copied the file from 

```
cp -r /work/pbgg8900/instructor_Data/Final_Exam_Data_PBGG8900
```

Downloaded genome and annotation file from https://figshare.com/articles/dataset/Genome_assembly_and_annotation_of_the_American_sweetgum_Liquidambar_styraciflua_/26076514

to my local computer and the I uploaded them to the cluster as curl and wget was not working 

```
scp ~/Desktop/Lst.genome.fasta ss70339@teach.gacrc.uga.edu:/scratch/ss70339/Final_Exam_Data_PBGG8900/Genome/
scp ~/Desktop/Lst.gene.gff ss70339@teach.gacrc.uga.edu:/scratch/ss70339/Final_Exam_Data_PBGG8900/Genome/
```

I arranged raw data in Rawdata, separate folder for Analysis under which I am defining each step folder like 01_FastQC, 02_Trimming........ Following are the steps that I followed in sequence. 

1. FastQC of trimmed data 
Here I created a bash script where I created a loop so that same script runs in each sample. Here is the code,  

```
#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=01:00:00
#SBATCH --output=fastqc.out
#SBATCH --error=fastqc.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

# Load module
module purge
module load FastQC

# Move to Analysis directory (optional safety)
cd /scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis

# Create output directory
mkdir -p results

# Run FastQC on all raw data
fastqc -t 6 -o results ../Rawdata/*.fq.gz
```

2. For trimming the data is single paired so cu

```
#!/bin/bash
#SBATCH --job-name=trim
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --output=trim.out
#SBATCH --error=trim.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module purge
module load cutadapt

# Stay in this directory
cd /scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/02_Trimming

# Make output folder
mkdir -p trimmed_reads

# Loop through all raw files
for file in /scratch/ss70339/Final_Exam_Data_PBGG8900/Rawdata/*.fq.gz
do
    base=$(basename $file .fq.gz)

    cutadapt \
    -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
    -q 20 \
    -m 30 \
    -o trimmed_reads/${base}_trimmed.fq.gz \
    $file
done
```

3. FastQC in the trimmed data 
```
#!/bin/bash
#SBATCH --job-name=fastqc_trim
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=6
#SBATCH --mem=12G
#SBATCH --time=01:00:00
#SBATCH --output=fastqc_trim.out
#SBATCH --error=fastqc_trim.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module purge
module load FastQC

# Go to this folder
cd /scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/03_FastQC

# Make results folder
mkdir -p results

#change folder to the trimmed data
ls /scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/02_Trimming/trimmed_reads/*.fq.gz

# Run FastQC
fastqc -t 6 \
-o results \
/scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/02_Trimming/trimmed_reads/*.fq.gz
```

4. Alignment/Mapping

```
#!/bin/bash
#SBATCH --job-name=align
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=06:00:00
#SBATCH --output=align.out
#SBATCH --error=align.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

module purge
module load BWA/0.7.18-GCCcore-13.3.0
module load SAMtools/1.18-GCC-12.3.0

cd /scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/05_Alignment

mkdir -p bam

REF=/scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/04_index_genome/Lst.genome.fasta
READS=/scratch/ss70339/Final_Exam_Data_PBGG8900/Analysis/02_Trimming/trimmed_reads

for file in ${READS}/*.fq.gz
do
    base=$(basename "$file" _trimmed.fq.gz)

    bwa mem -t 8 "$REF" "$file" | samtools view -bSh -o bam/${base}.bam

    samtools sort -@ 4 -o bam/${base}_sorted.bam bam/${base}.bam
    samtools index bam/${base}_sorted.bam

done
```

after that I copied all the sorted.bam and sorted.bam.bai files to 06_GATK folder with the command

```
cp ../05_Alignment/bam/*_sorted.bam .
cp ../05_Alignment/bam/*_sorted.bam.bai .
```

