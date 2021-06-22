# Install LoFTK
The scripts will work within the context of a certain Linux environment - in this case we have tested LoFTK on CentOS7 with:

1. Simple Linux Utility for Resource Management (SLURM).
  To clone [`LoFTK` for SLURM](https://github.com/CirculatoryHealth/LoFTK/tree/LoFTK_SLURM) (default:[`master`](https://github.com/CirculatoryHealth/LoFTK/tree/master)):
  ```bash
  git clone https://github.com/CirculatoryHealth/LoFTK.git
  ```  


2. Sun Grid Engine (SGE).
  To clone [`LoFTK` for SGE](https://github.com/CirculatoryHealth/LoFTK/tree/LoFTK_SGE):
  ```bash
  git clone -b LoFTK_SGE https://github.com/CirculatoryHealth/LoFTK.git`
  ```

# Requirments 
- ####  [`Perl` >= 5.10.1`](https://www.perl.org/get.html)

- #### `Bash`

- #### [Ensembl Variant Effect Predictor (VEP)](https://github.com/Ensembl/ensembl-vep) 
  See [documentation](http://www.ensembl.org/info/docs/tools/vep/script/vep_download.html) for full installation instructions.

  - Additional CPAN modules 

    The following modules are required to use `VEP` along with `LOFTEE`. 
      - [DBD::mysql](http://search.cpan.org/~michielb/DBD-mysql/lib/DBD/mysql.pm) - required for database access (`--database` or `--cache` without `--offline`)
      - [Bio::DB::BigFile](http://search.cpan.org/~lds/Bio-BigFile-1.07/lib/Bio/DB/BigFile.pm) - required for reading custom annotation data from BigWig files


- #### [LOFTEE](https://github.com/konradjk/loftee)
We recommend you to download `LOFTEE` that corresponded to your data Genome assembly (GRCh37 or GRCh38)
  1. [`LOFTEE`](https://github.com/konradjk/loftee) for GRCh37
     The following files are required to be downloaded. 
     - Ancestral sequence [`(human_ancestor.fa[.gz|.rz])`](https://github.com/konradjk/loftee#:~:text=slow%29.%20Default%3A%20fast.-,human_ancestor_fa,-Location%20of%20human_ancestor)
     - PhyloCSF database [`(phylocsf.sql)`](https://github.com/konradjk/loftee#:~:text=checked%20and%20filtered.-,conservation_file,-The%20required%20SQL) for conservation filters

  2. [`LOFTEE`](https://github.com/konradjk/loftee/tree/grch38) for GRCh38
     The following files are required to be downloaded.
       - GERP scores bigwig [`(gerp_bigwig)`](https://github.com/konradjk/loftee/tree/grch38#:~:text=contain%20this%20path.-,gerp_bigwig,-Location%20of%20GERP)
       - Ancestral sequence [`(human_ancestor_fa)`](https://github.com/konradjk/loftee/tree/grch38#:~:text=download%20for%20GRCh38.-,human_ancestor_fa,-Location%20of%20human_ancestor)
       - PhyloCSF database [`(loftee.sql.gz)`](https://github.com/konradjk/loftee/tree/grch38#:~:text=checked%20and%20filtered.-,conservation_file,-Location%20of%20file)

- #### [`samtools`](https://github.com/samtools/samtools) (must be on path)
To export the path of `samtools` to your shell PATH, you need to execute the following command:
```bash
$ export PATH=/directory_to_your_samtools/:$PATH
```
or you can insert the command above in your `.bash_profile` or `.bashrc` in you home directory.

