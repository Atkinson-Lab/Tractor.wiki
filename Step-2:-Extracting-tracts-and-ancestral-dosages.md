**This page describes the Tractor step in which we extract the tracts that relate to each component ancestry into their own VCF genotype files and calculate the alternate allele dosage on each ancestry backbone across the genome for each individual.**

This step is implemented with the script *ExtractTracts.py* and expects as input the VCF and RFmix msp files. You can input the unkinked files from the previous step if you chose to correct switch errors, or go straight from the original data. 

Multiple files are output from this, including counts for each individual at each position for 1) the number of copies of each ancestry at that spot (0, 1, or 2 for each ancestry, summing to 2 overall), 2) the number of alternate alleles on each ancestral background (0, 1, or 2 for each ancestry, summing to no more than 2 overall), and 3) VCF files for each ancestry containing only genotype information from that ancestry's tracts. The rest of the genome will be represented as missing data.

Example usage: `python ExtractTracts.py --msp MSPFILE --vcf VCF`

Ancestry dosages output from here can be used in a local ancestry GWAS model as described in our [manuscript](https://www.biorxiv.org/content/10.1101/2020.05.17.100727v1.full) and on the next Wiki page, [Tractor GWAS](https://github.com/eatkinson/Tractor/wiki/Step-3:-Tractor-GWAS).

The ancestrally deconvolved files can be analyzed alongside larger cohorts of the ancestral composition they pertain to, as described more fully in the next step. 

Prior to loading files into Hail, the user should add a header. A header can be created from the input VCF file as follows:  
`awk '/CHROM/ { print ; if (++J >= 1) exit; }' FILE.vcf | cut -f1,2,3,10- | sed 's/#CHROM/CHROM/g' > header.txt`  
After which you could cat the dosage and haplotypes files after this header line:  
`cat header.txt dosages.txt > dosages_2.txt`  


**Notes**: 
We have now also added a version of the dosage extracting script that works on 3-way admixed samples. Usage is the same, calling *ExtractTracts-3way.py*.
