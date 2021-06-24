**LoFTK** creates 2 folders where the input data are reside (`ROOTDIR` in LoF.config):   
- [project_name]_**_Files_for_VCF_LoF**_: where the VEP analysis is executed.   
- [project_name]_**_LoF_output**_: where the calculation of LoF genes and variant is processed.   

The outputs of LoFTK composed of 4 parts: 

:information_source: _**Click on any output file to view its structure.**_ 

### Annotation of LoF variants using VEP and LOFTEE
- [[input_file_name]_**.vcf.vep.vcf.gz**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/content_unzip_files/demo_chr22_phased_imputed.vcf.vep.vcf): This is a VCF file that created by VEP and contains annotated LoF variants.  

### LoF genes outputs  
- [project_name]_**_gene.lof**_
- [project_name]_**_gene.counts**_

##
### LoF variants outputs   
- [project_name]_**_snp.lof**_
- [project_name]_**_snp.counts**_
- [project_name]_**_gene.lof.snps**_

## 
- [project_name]_**_output.info**_