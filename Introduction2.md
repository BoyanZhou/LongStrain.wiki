## 3.2 Step2: relative_abundance_aggregation
This step is optional. This processing gets the relative abundances of species and lists them in the order of decreasing. Generally, we can choose the top 30 species or species with relative abundance >1% in enough subjects (see the script used below). If you already have a list of target species, just skip this step. 
**But you can still refer to the species name generated in this step. Because the species names may be slightly different in different databases. Using the species name listed in the output of this step can make sure that the species will be found in the following steps.**
Assuming that you have processed the longitudinal data from three subjects: `subject1`, `subject2`, and `subject3`. 

```
python longstrain.py  
-m relative_abundance_aggregation  
-i PATH/all_subject_results  
-o PATH/all_subject_results  
-l PATH/all_subjects.log  
--subject_list subject1,subject2,subject3  
--output_combined_file PATH/all_subject_results/combined_relative_abundance_file.txt
```

-m relative_abundance_aggregation is the processing mode for step2;
-i PATH/all_subject_results is the output directory of the step1 and the input directory of the step2;
-o PATH/all_subject_results is the output directory, which should be same with the input directory;
-l PATH/all_subjects.log is the absolute path of log file;
--subject_list subject1,subject2,subject3 is the name of all input subject, separated by ",";
--output_combined_file PATH/all_subject_results/combined_relative_abundance_file.txt is the absolute path of aggregated relative abundance of all species.