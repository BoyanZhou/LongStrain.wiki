## 3.2 Step2: relative_abundance_aggregation
This step is optional. This processing gets the relative abundances of species and lists them in the order of decreasing. Generally, we can choose the top 30 species or species with relative abundance >1% in enough subjects (see the script **species_filter.py** in the second half of step 2). If you already have a list of target species, skip this step.  
**But you can still refer to the species name generated in this step because the species names may be slightly different in different databases. Using the species name listed in the output of this step can make sure that the species will be found in the following steps.**  
Assuming that you have processed the longitudinal data from three subjects: `subject1`, `subject2`, and `subject3` in **step1**. The taxonomic results of all samples from three subjects by Kraken2 have been stored in `{Result_all}/all_subject_results`. In this example, we still add the log file information to the log file in step-1 (`{Result_all}/all_subjects.log`). In the first half of step-2, we can get the aggregated relative abundance of all species from the three target subjects in the specified absolute file path `{Result_all}/combined_relative_abundance_file.txt` like below.

![1707159390538](https://github.com/BoyanZhou/LongStrain/assets/24690858/eb0dbcfe-635d-46f1-b89d-ee7d053c9a58)


```
python {Dir_Path}/longstrain.py  
-m relative_abundance_aggregation  
-i {Result_all}/all_subject_results  
-o {Result_all}/all_subject_results  
-l {Result_all}/all_subjects.log  
--subject_list subject1,subject2,subject3  
--output_combined_file PATH/all_subject_results/combined_relative_abundance_file.txt
```


* ```-m relative_abundance_aggregation``` to process step2, need to specify the working mode **relative_abundance_aggregation**;
* ```-i {Result_all}/all_subject_results``` is the output directory of the step1 and the input directory of the step2;
* ```-o {Result_all}/all_subject_results``` is the output directory, which should be the same as the input directory;
* ```-l {Result_all}/all_subjects.log``` is the absolute path of log file;
* ```--subject_list subject1,subject2,subject3``` is the name of all input subjects, separated by ",";
* ```--output_combined_file {Result_all}/combined_relative_abundance_file.txt``` is the absolute path of aggregated relative abundance of all species.

## 3.2b Step2b: filter target species
In the step2b, you can get the list of species names according to the criteria specified by yourself. To implement this function, we release a dedicated script **species_filter.py** along with LongStrain. You can select the target species names by mean relative abundance. For example, users can get the top 20 species in mean relative abundance by specifying the option `-n 20`. For example, you can specify the absolute path of the input relative abundance file by `-i {Result_all}/combined_relative_abundance_file.txt` and specify the absolute path of the output file by `-o {Result_all}/selected_species_name_concatenated.txt`. In the output file, the species names are concatenated by "," like `Akkermansia_muciniphila,Bifidobacterium_longum,...`.  

```
python {Dir_Path}/species_filter.py 
-i {Result_all}/combined_relative_abundance_file.txt 
-o {Result_all}/selected_species_name_concatenated.txt 
-n 20
```
If you want to filter the species names by the threshold of mean relative abundance, e.g. 0.01, you can replace the option `-n 20` with the option `-m 0.01`.  
If you want to get the species with >5% relative abundance in at least 50% of samples, you replace the option `-n 20` with the option `-r 0.05 -p 0.5`.


***


## 3.3 Step3: build_species_reference
In this step, you will need to build the reference genome for the representative genome of the species selected in **Step2** (or the target species you specified). These reference genomes will be used in the following steps of alignment by **Bowtie2** and processing by **SAMtools**.  
You can give the species list by option `--target_species_list`, in which the species names are concatenated by **","** (the blank space in the species name should be replaced by **"_"**, see the example below). Assuming that you want to build the database under the directory `{PATH}/LongStrain_ref_database` for two species **_Akkermansia muciniphila_** and **_Bifidobacterium_longum_**.
![1707153368833](https://github.com/BoyanZhou/LongStrain/assets/24690858/618071c2-b324-43f3-a0f3-a49c1a31374b)

**Note that**, if the reference genome of the species you provided has been built under the directory `{PATH}/LongStrain_ref_database`, it will not be built again. That is to say, **the reference genome of one species only needs to be built once**.

```
python {Dir_Path}/longstrain.py  
-m build_species_reference  
--reference_built_path {PATH}/LongStrain_ref_database  
--target_species_list Akkermansia_muciniphila,Bifidobacterium_longum  
-l {Result_all}/all_subjects.log  
--kraken_database {PATH_to_kraken_database}/NCBI_standard 
```
If you want to use the recommended GTDB, you need to replace the `--kraken_database` with the other two options `--GTDB_dict` and `--GTDB_rep_genome_dir` as below:  

```
--GTDB_dict {Dir_Path}/gtdb_dict.json, use this option only if you use the GTDB of Kraken2
--GTDB_rep_genome_dir {PATH}/GTDB_rep_genome 
```

`{Dir_Path}/gtdb_dict.json` is the full path of GTDB_dict_json and `{PATH}/GTDB_rep_genome` is the directory where the representative genomes of GTDB are uncompressed (use this option only if you use the GTDB of Kraken2).

***


## 3.4 step4: reads_assignment
Following the steps above, in this step, reads are assigned to the target species by Kraken2 under the directory of the previous output `{Result_all}/all_subject_results`.  
For each subject, a folder will be created, e.g. `{Result_all}/all_subject_results/subject1`. Suppose you have three subjects `subject1`,`subject2`,`subject3`. You can run the command line below:    

```
python {Dir_Path}/longstrain.py 
-m reads_assignment 
-i {Result_all}/all_subject_results 
--taxon_species_json {Dir_Path}/taxon_species_name.json 
--subject_list subject1,subject2,subject3 
--reference_built_path {PATH}/LongStrain_ref_database 
--target_species_list Akkermansia_muciniphila,Bifidobacterium_longum 
-l {Result_all}/all_subjects.log
```

* ```-m reads_assignment``` is the processing mode for step4;  
* ```-i {Result_all}/all_subject_results``` is the input and output directory of the step4;  
* ```--taxon_species_json {Dir_Path}/taxon_species_name.json``` is the absolute path of the database of taxon ID, this file is downloaded with the code and under the same directory with longstrain.py;  
* ```--subject_list subject1,subject2,subject3``` is the name of all input subject, separated by ",";  
* ```--reference_built_path {PATH}/LongStrain_ref_database``` is the absolute path of directory where the species's reference database is built in step3;
* ```--target_species_list Bifidobacterium_longum,Akkermansia_muciniphila``` is the list of target species separated by ",", in which blank should be replaced by "_";
* ```-l {Result_all}/all_subjects.log``` is the absolute path of log file.


## 3.5 step5: longitudinal_analysis
This is the final step of LongStrain analysis. The main output of LongStrain are strains' variants in VCF format and proportions of the primary and secondary strain at each time point.
```
python {Dir_Path}/longstrain.py 
-m longitudinal_analysis 
-i {Result_all}/all_subject_results
-o {Result_all}/all_species_summary 
--taxon_species_json {Dir_Path}/taxon_species_name.json 
--reference_built_path /Path_to_LongStrain_database 
--subject_list subject1,subject2,subject 
--target_species_list Akkermansia_muciniphila,Bifidobacterium_longum
-l {Result_all}/all_subjects.log
```

* ```-m reads_assignment``` is the processing mode for step4;  
* ```-i {Result_all}/all_subject_results``` is the input of the step5, which is also the input and output of the step5;  
* ```-o {Result_all}/all_species_summary``` is the output directory of summary result of target species;  
* ```--taxon_species_json Path_to/taxon_species_name.json``` is the absolute path of the database of taxon ID, this file is downloaded with the code and under the same directory with longstrain.py;  
* ```--reference_built_path /Path_to_LongStrain_database``` is the absolute path of directory where the species's reference database is built in step3;
* ```--subject_list subject1,subject2,subject3``` is the name of all input subject, separated by ",";  
* ```--target_species_list Akkermansia_muciniphila,Bifidobacterium_longum``` is the list of target species separated by ",", in which blank should be replaced by "_";  
* ```-l {Result_all}/all_subjects.log``` is the absolute path of log file.  

## Output examples on the next page
https://github.com/BoyanZhou/LongStrain/wiki/Ouptut-Example

Please contact [boyanzhou1992@gmail.com](mailto:boyanzhou1992@gmail.com) for any questions or bug reporting.

