For softlink 

```
ln -s /scratch/ss70339/Rose_Genome_Assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
ln -s /scratch/ss70339/Rose_Genome_Assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .
```


```
#!/bin/bash
#SBATCH --job-name=BUSCO
#SBATCH --partition=batch
#SBATCH --ntasks=2
#SBATCH --cpus-per-task=4
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH --output=BUSCO_%A.out
#SBATCH --error=BUSCO_%A.err


ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```