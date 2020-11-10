**This page is devoted to describing our scripts to detect and correct switch errors in phased data using local ancestry to recover long-range tracts. See Figure 2 in our [manuscript](https://www.biorxiv.org/content/10.1101/2020.05.17.100727v1.full) for additional context. A switch error is defined as a swap in ancestries within a 1 cM window to opposite strands conditioned on heterozygous ancestral dosage.** 

## Identifying and correcting switch errors in local ancestry calls
The first step is to detect strand flips in the data by utilizing local ancestry information. This step uses RFmix ancestry calls as input and is implemented with the script *UnkinkMSPfile.py*, which tracks switch locations and corrects them. Output consists of 2 files: a text file documenting switch locations for each individual (input msp file name suffixed with "switches") and a corrected local ancestry file (input msp file name suffixed with "unkinked"), as in unkinking a garden hose. In other words, this first step recovers long range tracts which are disrupted by statistical phasing using the local ancestry calls, and outputs the location of the identified strand switches.

Example usage: `python UnkinkMSPfile.py --msp FILENAME_STEM`


## Correcting switch errors in genotype data

Next we also need to correct switch errors in the phased genotype file (VCF format). This recovers fuller haplotypes and improves the long-range tract distribution. This step is implemented with the script *UnkinkGenofile.py* and expects as input the phased VCF file that was fed into RFmix and the 'switches' file generated with the previous step. This *switches* file is used to determine the positions that need to be flipped in the VCF file. 

Example usage: 
```python UnkinkGenofile.py --switches SWITCHES_FILE --genofile INPUT_VCF```



**Notes:**
Stem filenames will be appended in each step. The first step expects the standard .msp.tsv extension from RFMix ancestry calls as input. The second step expects a VCF file with the .vcf extension.

Currently, the tract recovery step is only implemented for a 2-way admixed setting. We hope to extend this to multi-way admixture settings in future releases. All subsequent steps are compatible with multi-way admixed cohorts.

Tractor expects all VCF files to be phased (i.e. genotypes contain pipes rather than slashes), and to have had their INFO and FORMAT annotations stripped prior to running. This can be accomplished with bcftools on bgzipped and tabix indexed vcfs:

```
bgzip file.vcf
tabix -p vcf file.vcf.gz
bcftools annotate -x INFO,^FORMAT/GT file.vcf.gz > stripped_file.vcf
```
