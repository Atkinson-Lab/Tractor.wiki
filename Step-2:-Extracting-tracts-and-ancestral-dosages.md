**This page describes the step in which we extract the tracts that relate to each component ancestry into their own VCF genotype files and calculate the ancestry haplotype and alternate allele counts on each ancestry backbone across the genome for each individual.**

This step is implemented with the script *ExtractTracts.py* and expects as input the stem names of the VCF (gzipped allowed) and RFmix msp files. You can input the unkinked files from the previous step if you chose to correct switch errors, or go straight from the original data. This script can now accept ancestry calls from an arbitrary number of ancestries.

Multiple files are output from this, including counts for each individual at each position for 1) the number of copies of each ancestry at that spot (0, 1, or 2 for each ancestry, summing to 2 overall), 2) the number of alternate alleles on each ancestral background (0, 1, or 2 for each ancestry, summing to no more than 2 overall), and 3) VCF files for each ancestry containing only genotype information from that ancestry's tracts. The rest of the genome will be represented as missing data, including some half-calls. Specify the number of component ancestries with --num-ancs, the default is 2. If your VCF file is gzipped, include the flag --zipped.

Example usage: `python ExtractTracts.py --msp MSP_FILE --vcf VCF_FILE --num-ancs 2`

Ancestry dosages output from here can be used in a local ancestry GWAS model as described in our manuscript and on the next Wiki page, [Tractor GWAS](https://github.com/eatkinson/Tractor/wiki/Step-3:-Tractor-GWAS).

The ancestrally deconvolved files can be analyzed alongside larger cohorts of the ancestral composition they pertain to, as described more fully in the next step. 


**Notes**: 
We have now also added functionality for multi-way admixed populations! This script is written for python version 3.
