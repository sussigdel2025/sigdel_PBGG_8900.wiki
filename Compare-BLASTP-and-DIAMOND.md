BLASTP and DIAMOND are commonly used tools for protein sequence alignment and homology detection. While BLASTP is considered the traditional standard, DIAMOND is designed for faster performance with comparable accuracy. 

For total number of alignment 
```
wc -l mgProteome_vs_zebrafish.blastp.tsv. #to know the total number of alignment 
wc -l mgProteome_vs_zebraf.txt
```

Query protein with at least one hit
```
cut -f1 mgProteome_vs_zebrafish.blastp.tsv | sort -u | wc -l
cut -f1 mgProteome_vs_zebraf.txt | sort -u | wc -l
```
BLASTP produced a total of 4,007 alignments, whereas DIAMOND produced 699 alignments. When considering unique query proteins with at least one hit, BLASTP identified homologs for 191 query sequences, while DIAMOND identified homologs for 121 query sequences. 

For example, for query protein MG_002, both tools identified the same top zebrafish protein (NP_997830.1) as the best hit. The percent identity and bitscore values were highly similar between, BLASTP:49.153% identity, bitscore 60.1 and DIAMOND:49.3% identity, bitscore 61.6, indicating strong agreement in high-confidence matches. 

This shows that BLASTP generated considerably higher number of total alignment and identified more query proteins with hits compared to DIAMOND. This suggest that BLASTP is more sensitive and detects a larger number of weaker or lower-scoring matches. In contrast DIAMOND produces fewer alignments, may be optimized for speed and higher-confidence matches. 
