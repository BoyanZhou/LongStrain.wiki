The results of a given species for three subjects are stored under the folder of the corresponding species.

***

## 4.1 Strain Proportion
The first main output of LongStrain is the proportions of primary strain, secondary strain, and possible noise strain across the longitudinal samples within a subject. You only need to focus on the primary strain and possible secondary strain (the results of noise strains are inaccurate). It's worth noting that the primary strain and the secondary strain are subject-specific. That is to say, **the primary strains (or the secondary strains) are not necessarily the same in different subjects**.  
Below is an example of strain proportion results across three time points for a given species within a subject.  

![strain_prop_example](https://github.com/BoyanZhou/LongStrain/assets/24690858/fbdf0356-d1b3-4330-8d30-96c3ddd71ef6)


## 4.2 Genome-Wide SNVs
The genotypes of the primary strain and the secondary strain are provided in VCF format. The noise strain can be ignored.  
![vcf_example](https://github.com/BoyanZhou/LongStrain/assets/24690858/2cbfaf10-ba0a-4948-8c71-f068ba3bec0a)

## 4.3 Horizontal Coverage at Species Level
In the file `{subject_name}_horizontal_genome_coverage.txt`, for a given species within a subject, there is a horizontal coverage summary at the coverage depths of 1X, 5X, and 10X at all time points.  
Below is a simple example of a given species at time point **t0** at different coverage depths.  
![horizontal_coverage_example](https://github.com/BoyanZhou/LongStrain/assets/24690858/647641d5-ffb3-4d46-be45-da7a164a231f)


## 4.4 ANIs between strains and representative genome
In this output, LongStrain provides the Average Nucleotide Identities (ANIs) between the primary strain and the representative genome, between the secondary strain and the representative genome, and between the primary and secondary strains themselves.

<img width="763" alt="ANI_example_plot" src="https://github.com/BoyanZhou/LongStrain/assets/24690858/b06b2af5-aff2-4f26-a9c8-d36af35c9eed">
