```
#!/bin/bash
#SBATCH --job-name=fastqc_SRR7774156
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=02:00:00
#SBATCH --output=fastqc_%A.out
#SBATCH --error=fastqc_%A.err
```

#Load FastQC
```
module load FastQC/0.12.1-Java-11
```

#Go to your directory
```
cd /scratch/ss70339/Commandline_Lab/SRR7774156
```

#Make output folder
```
mkdir -p results
```

#Run FastQC on read 1
```
fastqc -o results SRR7774156_1.fastq
```

#Run FastQC on read 2
```
fastqc -o results SRR7774156_2.fastq
```
