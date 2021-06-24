**LoFTK** creates 2 folders where the input data are reside (`ROOTDIR` in LoF.config). 
The outputs of LoFTK composed of 4 parts: 

### Annotation of LoF variants using VEP and LOFTEE
- [input_file_name]_**.vcf.vep.vcf.gz**_: This is a VCF file that created by VEP and contains annotated LoF variants. 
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