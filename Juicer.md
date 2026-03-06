```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Juicer
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G
#SBATCH --time=4:00:00
#SBATCH --output=Juicer.out
#SBATCH --error=Juicer.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt

```

Juicer is very particular about the fastq naming so be careful and it should be R1.fastq and R2.fastq

Also juicer is particular about the folder arrangement 
Primary 
