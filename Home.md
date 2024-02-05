# 1. Workflow of LongStrain
![Fig1_20231026](https://github.com/BoyanZhou/LongStrain/assets/24690858/a1e4ae99-a2a4-43be-ba41-0d4fd510cac4)

**A** Raw reads are assigned at the species level by Kraken2.  
**B** Assigned reads are aligned to the representative genome of each species from the database.  
**C** Within each species, SNVs and strain proportions are inferred jointly by our algorithm in longitudinal or concurrent samples.  
**D** LongStrain outputs SNVs and proportions of the primary and secondary strains in longitudinal or concurrent samples.  
**E** Examples illustrating the application of LongStrain’s output.  

---

# 2. Start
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

## 2.2 Installation

1. Install the required software and packages mentioned above   
> Specifically, for the database of Kraken2. You can install the default database of Kraken2 (NCBI) or the GTDB database (*We suggest using GTBD*), which will affect the downstream analysis. No matter which one you download, you need to specify the corresponding one in the following steps according to our instructions.  
2. Download all files of LongStrain and deposit them under a specified directory `Dir_Path` 

## 2.3 Input
The input of LongStrain is longitudinal raw metagenomic data in fastq format (i.g. ```.fq``` or ```.fq.gz```). Since we target on longitidual data, we assume that there are > one longitudinal sample for each subject. **The samples for a specified subject should be stored in the same folder**.   

***

# 3. Processing steps
## 3.1 step1: fastq_preprocess
Process the longitudinal samples of each subject in turn. Repeat this step until samples from all subjects are processed.  
In the example below, for subject ID `*subject1*`, there are 2 longitudinal samples at time points (i.e. `*t1*` and `*t2*`). The paired-end raw sequencing data are stored under the folder `*{Data_path}/subject1*`. The output folder of all subjects is `*{Result_all}*`. The filenames of the raw sequencing data at two time points are `*subject_t1_R1.fastq.gz*, *subject_t1_R2.fastq.gz*` and `*subject_t2_R1.fastq.gz*, *subject_t2_R2.fastq.gz*`.  
We assume that you have built the default database (NCBI) of Kraken2 under the folder `{PATH_to_kraken_database}/NCBI_standard`.

``` 
python {Dir_Path}/longstrain.py  
-m fastq_preprocess  
-i {Data_path}/subject1  
-o {Result_all}/all_subject_results  
-l {Result_all}/all_subjects.log   
-s subject1  
-p subject_t1,subject_t2  
-f subject_t1_R1.fastq.gz,subject_t1_R2.fastq.gz:subject_t2_R1.fastq.gz,subject_t2_R2.fastq.gz  
--kraken_database {PATH_to_kraken_database}/NCBI_standard  
```

* ```-m fastq_preprocess``` you need to specify the working mode of step1 -- **fastq_preprocess**;
* ```-i {Data_path}/subject1``` *subject1* is a subfold under {Data_path}, where all longitudinal fq files from subject1 are stored;
* ```-o {Result_all}/all_subject_results``` is the directory to store results from all subjects;
* ```-l {Result_all}/all_subjects.log``` is the absolute path of log file **all_subjects.log**;
* ```-s subject1``` **subject1** is the name of an input subject, one subject each time;
* ```-p subject_t1,subject_t2``` are prefix of longitudinal samples of **subject1**, separated by ",";
* ```-f subject_t1_R1.fastq.gz,subject_t1_R2.fastq.gz:subject_t2_R1.fastq.gz,subject_t2_R2.fastq.gz```  are corresponding longitudinal samples, fastqs from different samples separated by ':', paired fastqs from one sample separated by ',';
* ```--kraken_database {PATH_to_kraken_database}/NCBI_standard``` is the path to the directory of the standard database of Kraken2.

**MORE INFORMATION ON NEXT PAGE**  
https://github.com/BoyanZhou/LongStrain/wiki/Introduction2

