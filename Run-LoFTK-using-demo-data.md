Here, we describe how to use `LoFTK` to predict LoF variants and genes from imputed demo data in **IMPUTE2** and **VCF**. 

Note: Both data formats are in **GRCh37** assembly.

## IMPUTE2 output files
* You can find data in `data/input_IMPUTE2` or download demo data from [here](https://github.com/CirculatoryHealth/LoFTK/tree/master/data/input_IMPUTE2)

## VCF 
* You can find data in `data/input_VCF` or download demo data from [here](https://github.com/CirculatoryHealth/LoFTK/tree/master/data/input_VCF)

## Run LoFTK 
You must set up `LoF.config` with proper adjustments as described in this [Configuration instruction](https://github.com/CirculatoryHealth/LoFTK/wiki/Configuration). 

:warning: Always use the full path to the configuration file, e.g. use $(pwd)

Now, you can execute the below command:
```bash
bash run_loftk.sh $(pwd)/LoF.config
```



