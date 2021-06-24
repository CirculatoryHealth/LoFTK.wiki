**`LoFTK`** can analyze data from both genotyped and sequenced genomes. Two common file formats are permitted as inputs:   

  **1. Variant Call Format** [(VCF)](https://samtools.github.io/hts-specs/VCFv4.2.pdf)   
  - The VCF must be compressed using `gzip` command and having the `.gz` extension. 
  - Most important thing is to check genotypes `GT` exist in the VCF file, as shown below: 
  ![](https://github.com/CirculatoryHealth/LoFTK/blob/master/docs/images/VCF_GT.png)


  :exclamation: We provide VCF files as example data for chr 20, 21 and 22 [here](https://github.com/CirculatoryHealth/LoFTK/tree/master/data/input_VCF)
##
  **2. IMPUTE2 output format**   
  There are 4 files needed to be in the same directory with the following extensions: (checking on the following files will direct you to an example file) 
  - `.allele_probs.gz`  
  - `.haps.gz`   
  - `.info`   
  - `.sample`, see example data [here](https://github.com/CirculatoryHealth/LoFTK/tree/master/data/input_IMPUTE2).  
```diff
+ this will be highlighted in green
- this will be highlighted in red
```


  More information about these files can be found [here](https://mathgen.stats.ox.ac.uk/impute/impute_v2.html#output_options).  