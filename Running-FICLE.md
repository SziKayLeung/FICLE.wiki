### Table of Contents
* [Structure](#Structure)
* [Dependencies](#Dependencies)
* [Installation](#Installation)
* [Pre-requisites](#Pre-requisites)
* [Getting ready](#getting-ready)
* [FICLE arguments and usage](#ficle-arguments)



<hr style="height:0.2px;border:none;color:#333;background-color:#333;">

### Structure
FICLE is based on one executable python(3) script: `ficle.py`. The `src` folder contains all the auxiliary scripts and functions required.

### Dependencies 
Python-related libraries
* gtfparse
* pandas
* NumPy

External:
* SQANTI3
* [CPAT](https://cpat.readthedocs.io/en/latest/#installation)
* gtfToGenePred and genePredToBed

### Installation
1. Install Anaconda or Miniconda. 
2. Clone the git repository into folder of choice:  
`https://github.com/SziKayLeung/FICLE.git`
3. Create a conda environment using the FICLE.conda_env.yml script available in the main FICLE folder:
```
cd FICLE
conda env create -f ficle.condaEnv.yml
source activate ficle
```

### Pre-requisites
1. Download the reference genome annotation of interest in GTF format, which can be found in GENCODE or CHESS. Subset this gtf to the target gene(s) of interest, using [subset_reference_by_gene.py](https://github.com/SziKayLeung/FICLE/blob/master/reference/subset_reference_by_gene.py). An example of usage to subset the _App_ and _Mapt_ gene from the mouse reference annotation is provided below. This will generate two separate corresponding gtf files, `App_gencode.gtf` and `Mapt_gencode.gtf`, in the output directory.

```
python subset_reference_by_gene.py --r <path/to/gencode.vM22.annotation.gtf> --glist App,Mapt --o <path/to/output/directory>
```
2. Run SQANTI3 QC and filtering with generation of a filtered classification file. See [SQANTI3 Git repository](https://github.com/ConesaLab/SQANTI3) for more details. 

3. Run CPAT on the long-read-derived fasta (preferably from SQANTI3), which can be obtained from following the [long-read processing pipeline](https://github.com/SziKayLeung/FICLE/wiki/Introduction-to-FICLE), to generate the `ORF_prob.best.tsv`.
```
cpat.py -x Mouse_Hexamer.tsv -d Mouse_logitModel.RData -g <path/to/longRead.fasta> --min-orf=50 --top-orf=50 -o <path/to/output/directory>
```

4. Generate a bed file from the long-read-derived GTF.
```
gtfToGenePred <path/to/longRead.gtf> longRead.genePred
genePredToBed longRead.genePred longRead.bed12
sort -k1,1 -k2,2n longRead.bed12 > longRead_sorted.bed12
```

### <a name="getting-ready"></a>Getting ready
Before running FICLE, you will need to:
1. Activate the ficle conda environment:
```
-bash-4.2$ source activate ficle
(ficle)-bash-4.2$
```
2. Add scripts to path:
```
-bash-4.2$ FICLE_ROOT=<path/to/cloned/github/FICLE/>
-bash-4.2$ export PATH=$PATH:${FICLE_ROOT}
-bash-4.2$ export PATH=$PATH:${FICLE_ROOT}/reference
```


### <a name="ficle-arguments"></a>FICLE arguments and usage

FICLE accepts the following arguments:

```
usage: ficle.py [-h] [-n GENENAME] [-r REFERENCE] [-b INPUT_BED]
                [-g INPUT_GTF] [-c INPUT_CLASS] [--cpat CPAT] [-o OUTPUT_DIR]
                [-v]

Full Isoform Characterisation from (Targeted) Long-read Experiments

optional arguments:
  -h, --help            show this help message and exit
  -n GENENAME, --genename GENENAME
                        Target gene symbol
  -r REFERENCE, --reference REFERENCE
                        Gene reference annotation (<gene>_gencode.gtf)
  -b INPUT_BED, --input_bed INPUT_BED
                        Input bed file of all the final transcripts in long-
                        read derived transcriptome.
  -g INPUT_GTF, --input_gtf INPUT_GTF
                        Input gtf file of all the final transcripts in long-
                        read derived transcriptome.
  -c INPUT_CLASS, --input_class INPUT_CLASS
                        SQANTI classification file
  --cpat CPAT           ORF_prob.best.tsv file generated from CPAT
  -o OUTPUT_DIR, --output_dir OUTPUT_DIR
                        Output path for the annotation and associated files
  -v, --version         Display program version number.
```

##### Mandatory arguments
1. `--genename` : the target gene symbol of interest (i.e. App/APP), the syntax of which should match the `associated_gene` column in the output SQANTI classification file
2. `--reference` : target gene reference gtf (see Pre-requisite 1)
3. `--input_bed` : long-read transcriptome sorted bed file (see Pre-requisite 4)
4. `--input_gtf` : long-read gtf (from SQANTI3 filtering)
5. `--input_class` : SQANTI filtering classification file (see Pre-requisite 2)
6. `--cpat` : CPAT output file (see Pre-requisite 3)

##### Usage example
To characterise App using FICLE: 
```
ficle.py --gene=App \
    --reference=<path/to/App_gencode.gtf> \
    --input_bed=<path/to/longRead_sorted.bed12> \
    --input_gtf=<path/to/longRead.gtf>  \
    ---input_class=<path/to/SQANTI_classificiation.txt> \
    --cpat=<path/to/cpat_ORF_prob.best.tsv>  \
    --output_dir=<path/to/output/directory>
```
