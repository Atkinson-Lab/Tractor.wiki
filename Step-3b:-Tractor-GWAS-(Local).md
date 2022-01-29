Here we provide a python script if you want to run Tractor locally.

## Dependencies

Tractor-local is implemented with Python 3. Please install the following packages before running the script:

* numpy
* pandas
* sklearn
* statsmodels


&nbsp;  

## Usage

`RunTractor.py` takes 4 arguments from the user:
```
python RunTractor.py --hapdose ExampleData --phe Phenotype.txt --method linear --out sumstats.txt
```
&nbsp;  

* `--hapdose`
This is the prefix of output files from [ExtractTracts.py](https://github.com/Atkinson-Lab/Tractor/blob/master/ExtractTracts.py). e.g. For a 2-way admixture population, you should have 4 file that looks like `ExampleData.anc0.hapcount.txt`, `ExampleData.anc1.hapcount.txt`, `ExampleData.anc0.dosage.txt`, and `ExampleData.anc1.dosage.txt`. To run `RunTractor.py`, simply pass the prefix `ExampleData` as the first argument. Make sure the order of samples and variants are consistent across files. `RunTractor.py` doesn’t do error check.

&nbsp;  

* `--phe`
This is the input for phenotype & covariates file. This is a tsv file with at least two columns: the first column is sample IDs; the second column is the phenotype. If you have more than 2 columns, the rest of them will be treated as covariates (e.g. principal components, admixture proportion etc). A typical phenotype file should look like
> ````
> IID	y	COV	...
> SAMPLE1	1	0.32933076689022	...
> SAMPLE2	1	1.42015135263198	...
> SAMPLE3	0	1.57285800531035	...
> SAMPLE4	0	-0.303899298288934	...
> SAMPLE5	1	0.491130537379353	...
> ...	...	...	...`
> ````

&nbsp;  

* `--method`
Either pass `linear` or `logistic`.

&nbsp;  

* `--out`
Name of the output summary statistics file (in tsv format). The file has at least 5 columns:

> * CHROM: chromosome
> * POS: position
> * ID: variant ID
> * REF: reference allele
> * ALT: alternate allele
> * ANC0EFF: effect size for anc0 risk alleles
> * ANC0P: unadjusted p value for anc0 risk alleles
> * ANC1EFF: effect size for anc1 risk alleles
> * ANC1P: unadjusted p value for anc1 risk alleles
> * ... (if more than 2 way admixture)


&nbsp;  

## To-Do-List
1. Allows .gz input and output
2. improve speed


