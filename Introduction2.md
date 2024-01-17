## 3.2 Step2: relative_abundance_aggregation
This step is optional. This processing gets the relative abundances of species and lists them in the order of decreasing. Generally, we can choose the top 30 species or species with relative abundance >1% in enough subjects (see the script **species_filter.py** in the second half of step 2). If you already have a list of target species, just skip this step.  
**But you can still refer to the species name generated in this step. Because the species names may be slightly different in different databases. Using the species name listed in the output of this step can make sure that the species will be found in the following steps.**  
Assuming that you have processed the longitudinal data from three subjects: `subject1`, `subject2`, and `subject3` in **step1**. The taxonomic results of all samples from three subjects by Kraken2 have been stored in `{Result_all}/all_subject_results`. In this example, we still add the log file information to the log file in step-1 (`{Result_all}/all_subjects.log`). In the first half of step-2, we can get the aggregated relative abundance of all species from the three target subjects in the specified absolute file path `{Result_all}/combined_relative_abundance_file.txt`.

```
python longstrain.py  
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

In the second half of step-2, you can get the list of species names according to the criteria specified by yourself. To implement this function, we release a dedicated script **species_filter.py** along with LongStrain. You can select the target species names by mean relative abundance. For example, users can get the top 20 species in mean relative abundance by specifying the option `-n 20`  

Or get the species with >5% relative abundance in at least 50% of samples by specifying the option `-r 0.05 -p 0.5`: 



