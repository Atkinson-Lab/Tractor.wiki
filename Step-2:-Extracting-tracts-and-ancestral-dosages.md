**This page describes the Tractor step in which we extract the tracts that relate to each component ancestry into their own VCF genotype files and calculate the alternate allele dosage on each ancestry backbone across the genome for each individual.**

Ancestry dosages can be used in a local ancestry GWAS model as described in our [manuscript](https://www.biorxiv.org/content/10.1101/2020.05.17.100727v1.full) and on the next Wiki page, [Tractor GWAS](https://github.com/eatkinson/Tractor/wiki/Step-3:-Tractor-GWAS).

The ancestrally deconvolved files can be analyzed alongside larger cohorts of the ancestral composition they pertain to. For example, an admixed African American individual could be run through the pipeline and separated into "European" and "African" chromosomal fragments to be considered alongside homogeneous European or African cohorts rather than being excluded from study due to population structure concerns. This step is implemented with the script *ExtractTracts.py* and expects as input the VCF and RFmix msp files. You can input the unkinked files from the previous step if you chose to correct switch errors, or go straight from raw data. 

Example usage: `python ExtractTracts.py --msp MSPFILE --vcf VCF`


**Notes**: 
We have now also added a version of the dosage extracting script that works on 3-way admixed samples. Usage is the same, calling *ExtractTracts-3way.py*.
