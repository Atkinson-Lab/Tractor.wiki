This page is devoted to describing our scripts to detect and correct strand flips using local ancestry to recover long-range tracts. See Figure 2 in our [manuscript](https://www.biorxiv.org/content/10.1101/2020.05.17.100727v1.full) for additional context.

A strand flip is defined as a switch within a 1 cM window to opposite strands of at least one component ancestries conditioned on heterozygous ancestral dosage. This step is implemented with the script UnkinkMSPfile.py, which tracks switch locations and unkinks your ancestry call RFmix output file. This recovers long range tracts which are disrupted by statistical phasing.

Example usage: `python UnkinkMSPfile.py --msp FILENAME_STEM`

Unkink the phased genotype file (VCF format) that was fed into RFmix. This improves long-range phasing accuracy in a manner informed by the local ancestry tract calls. This step is implememted with the script UnkinkGenofile.py and expects as input the phased VCF file that was fed into RFmix and the 'switches' file generated with step 1, which is used to determine the positions that need to be flipped in the VCF file.
Example usage: python UnkinkGenofile.py --switches SWITCHES_FILE --genofile INPUT_VCF

**Notes:**
Currently, the tract recovery step is only implemented for a 2-way admixed setting. We hope to extend this to multi-way admixture settings in future releases. All subsequent steps are compatible with multi-way admixed cohorts.

Tractor expects all VCF files to be phased (i.e. genotypes contain pipes rather than slashes), and to have had their INFO and FORMAT annotations stripped prior to running. This can be accomplished with bcftools on bgzipped and tabix indexed vcfs:

```
bgzip file.vcf
tabix file.vcf.gz
bcftools annotate -x INFO,^FORMAT/GT file.vcf.gz > stripped_file.vcf
```
