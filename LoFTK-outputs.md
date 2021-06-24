**LoFTK** creates 2 folders where the input data are reside (`ROOTDIR` in LoF.config):   
- [project_name]_**_Files_for_VCF_LoF**_: where the VEP analysis is executed.   
- [project_name]_**_LoF_output**_: where the calculation of LoF genes and variant is processed.   
##

**The outputs of LoFTK comprises 4 parts:**
:information_source: _Click on any output file to view its structure._ 

### Annotation of LoF variants using VEP and LOFTEE
- [[input_file_name]_**.vcf.vep.vcf.gz**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/content_unzip_files/demo_chr22_phased_imputed.vcf.vep.vcf): VCF file created by VEP along with LOFTEE and contains annotated LoF variants.  

### LoF genes outputs  
- [[project_name]_**_gene.lof**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/outputs/Test_VCF_gene.lof): shows predicted LoF genes as rows, and LoF variants strings for individuals. 
- [[project_name]_**_gene.counts**_](https://github.com/CirculatoryHealth/LoFTK/blob/master/data/outputs/Test_VCF_gene.counts): similar to gene.lof file but with replacing strings to 0, 1 or 2 for not carrying, 1-copy loss or 2-copy loss of LoF genes, respectively. 

   :bulb: _**gene.lof**_ and _**gene.counts**_ file have the same header where the first 7 columns are described in the below [table]() and the others are individual IDs. 


| Header                             | Description     |
| :---                               | :---           |
| gene_ID                            | Ensembl gene ID    |
| gene_symbol                        | Gene Symbol        |
| single_copy_LoF_frequency          | Frequency of 1-copy LoF genes (caused by heterozygous LoF variants) in population  |
| two_copy_LoF_frequency             | Frequency of 2-copy LoF genes (caused by homozygous or compound heterozygous LoF variants) in population       |
| heterozygous_carriers              | Number of individuals carrying heterozygous LoF variants       |
| homozygous_carriers                | Number of individuals carrying homozygous LoF variants       |
| compound_heterozygous_carriers     | Number of individuals carrying compound heterozygous LoF variants       |


##
### LoF variants outputs   
- [[project_name]_**_snp.lof**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/outputs/Test_VCF_snp.lof): shows predicted LoF variants as rows and thier strings for individuals.
- [[project_name]_**_snp.counts**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/outputs/Test_VCF_snp.counts): similar to snp.lof file but with replacing strings to 0, 1 or 2 for not carrying, 1-copy loss or 2-copy loss of LoF variants, respectively. 
- [[project_name]_**_gene.lof.snps**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/outputs/Test_VCF_gene.lof.snps): list LoF variants their frequencies from highest to lowest. 

   :bulb: _**snp.lof**_ and _**snp.counts**_ file have the same header where the first 9 columns are described in the below [table]() and the others are individual IDs. 

| Header                        | Description |
| :---                          | :---           |
| SNP_ID                        | SNP identifier     |
| Allele                        | Alternative allele       |
| Consequence                   | Consequence annotations from Ensembl VEP       |
| gene_ID                       | Ensembl gene ID       |
| gene_symbol                   | Gene Symbol       |
| heterozygous_LoF_frequency    | Frequency of heterozygous LoF variants in population       |
| homozygous_LoF_frequency      | Frequency of homozygous LoF variants in population       |
| heterozygous_LoF_carriers     | Number of individuals carrying heterozygous LoF variants       |
| homozygous_LoF_carriers       | Number of individuals carrying homozygous LoF variants       |

## 
- [[project_name]_**_output.info**_](https://raw.githubusercontent.com/CirculatoryHealth/LoFTK/master/data/outputs/Test_VCF_output.info): contains summary statistics of LoF genes and variants. 




Normal Text
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
table, th, td {
  border: 1px solid black;
  border-collapse: collapse;
}

table.center {
  margin-left: auto; 
  margin-right: auto;
}
</style>
</head>
<body>

<h2>Center a Table</h2>
<p>To center a table, set left and right margin to auto:</p>

<table class="center">
  <tr>
    <th>Firstname</th>
    <th>Lastname</th> 
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
  <tr>
    <td>John</td>
    <td>Doe</td>
    <td>80</td>
  </tr>
</table>

</body>
</html>
