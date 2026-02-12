```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=diamond_zebrafish
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=4-00:00:00
#SBATCH --output=diamond%j.out
#SBATCH --error=diamond_%j.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL
```
#Unload all other modules and load DIAMOND
```
module purge
module load DIAMOND/2.1.15-GCC-13.3.0  
``` 

#Create DIAMOND database
```
diamond makedb \
  --in zebrafish.1.protein.faa \
  -d zebrafish_diamond_db
```

#Run DIAMOND blastp
````
diamond blastp \
  -q mgProteome.fasta \
  -d zebrafish_diamond_db.dmnd \
  -p 4 \
  -o mgProteome_vs_zebraf
````