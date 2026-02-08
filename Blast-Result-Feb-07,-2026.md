Code for blast 


#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=blast_zebrafish
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=4G
#SBATCH --time=4-00:00:00
#SBATCH --output=blast%j.out
#SBATCH --error=blast_%j.err
#SBATCH --mail-user=ss70339@uga.edu    # Where to send mail
#SBATCH --mail-type=ALL

module purge
module load BLAST+/2.16.0-gompi-2024a

#creating BLAST database from zebra proteome .."
makeblastdb \
  -in zebrafish.1.protein.faa \
  -dbtype prot \
  -out zebrafish_blast_db

#Running BLASTP 
blastp \
  -query mgProteome.fasta \
  -db zebrafish_blast_db \
  -evalue 1e-5 \
  -num_threads 4 \
  -outfmt 6 \
  -out mgProteome_vs_zebrafish.blastp.tsv


