First softlink the required data

``````
ln -s /scratch/ss70339/Rose_Genome_Assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
ln -s /scratch/ss70339/Rose_Genome_Assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .

``````
#!/bin/bash
#SBATCH --job-name=3D
#SBATCH --partition=batch
#SBATCH --ntasks=2
#SBATCH --cpus-per-task=4
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH --output=3D_%A.out
#SBATCH --error=3Dtqc_%A.err


ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt

``````

For more information https://github.com/aidenlab/Juicebox
