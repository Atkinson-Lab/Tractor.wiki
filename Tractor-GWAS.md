### This page describes implementation of the Tractor local ancestry aware GWAS model. 

**Joint-analysis association model**
The local ancestry aware association model we describe is: 
>Y ~ b_0 + b_1 * X_1 + b_2 * X_2 + b_3 * X_3 + ... + b_k * X_k 
>
where X1 is the number of haplotypes of the index ancestry present at that locus for each individual, X2 is the number of copies of the risk allele coming from the first ancestry, X3 is copies coming from the second ancestry, and X4 to Xk are other covariates such as PCs or another metric of overall admixture fraction. This model produces ancestry-specific effect size estimates and p values, which can be extremely useful in post-GWAS efforts. A thorough description of Tractor and this GWAS model can be found in our [paper.](https://www.biorxiv.org/content/10.1101/2020.05.17.100727v1.full).

The recommended implementation of the Tractor joint analysis model uses the free scalable software framework, Hail (https://hail.is/). Hail can be run locally or on the cloud. It can be useful to build and test the pipeline in a Jupyter notebook when applying it to your own cohort data. For this reason, we supply an example Jupyter notebook, written in python-compatible Hail format, *Tractor-Example-GWAS.ipynb* that can be adapted for user data.

**GWAS on deconvolved ancestral segments**
Some users may instead prefer to use the deconvolved pieces of admixed cohorts in their GWAS rather than run our joint-analysis model. As described in the manuscript, this analysis style could be useful in large mixed collections where most individuals are of a homogenous group, and a smaller subset of individuals is admixed. 

The previous Tractor step, [Extracting tracts and ancestral dosages](https://github.com/eatkinson/Tractor/wiki/Extracting-tracts-and-ancestral-dosages), in addition to ancestry dosages produces multiple VCF files containing only the genotype information from each ancestral background. Other ancestries are blanked out as missing data to remove concerns over population structure. These files can be used in an association study alongside the relevant homogenous cohort data with the traditional GWAS model and the user's preferred software, such as plink. For example, European pieces of a deconvolved admixed cohort could be used alongside homogeneous European cohorts provided the backgrounds are sufficiently similar. 
