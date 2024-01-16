# 1. Workflow of LongStrain
![Fig1_20231026](https://github.com/BoyanZhou/LongStrain/assets/24690858/a1e4ae99-a2a4-43be-ba41-0d4fd510cac4)

**A** Raw reads are assigned at species level by Kraken2. 
**B** Assigned reads are aligned to the representative genome of each species from the database. 
**C** Within each species, SNVs and strain proportions are inferred jointly by our algorithm in longitudinal or concurrent samples. 
**D** LongStrain outputs SNVs and proportions of the primary and secondary strains in longitudinal or concurrent samples. 
**E** Examples illustrating the application of LongStrain’s output.

# 2. Tutorial
## 2.1 Requirements

1.  Kraken2 (tested with 2.0.8)  
https://ccb.jhu.edu/software/kraken2/
2.  Bowtie2 (tested with 0.16.0.1)  
http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
3.  samtools (tested with 1.9)  
http://www.htslib.org/doc/
4.  This code was written and tested on python 3.6.5, and requires the following packages:
    - numpy (tested with 1.19.5)
    - pysam (tested with 0.16.0.1)
    - pandas (tested with 1.1.5)
    
**Note:** Kraken2, Bowtie2, and samtools need to be added to the PATH Environment Variable. If you encounter issues, please try to run in an environment with these packages.