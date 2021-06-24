**LoFTK** works in parallel to predict LoF *variants* (heterozygote and homozygote) and calculate LoF *genes*  (1-copy and 2-copy losses). The outputs of LoFTK composed of 4 parts: 

### Annotation of LoF variants using VEP and LOFTEE
- [input_file_name]_**.vcf.vep.vcf.gz**_
### LoF genes outputs  
- [project_name]__**gene.lof_**
- [project_name]_gene.counts

##
### LoF variants outputs   
- [project_name]_snp.lof
- [project_name]_snp.counts
- [project_name]_gene.lof.snps

## 
- [project_name]_output.info