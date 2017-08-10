## File format
All input text files for circos plot **does not contain header line** and are **single space delimited** plain text files. Example input files can be downloaded from FUMA web application or from "example" directory of this repository.

Since this circos plot uses human chromosome karyotype, chromosome is coded with prefix "hs". For example, chromosome 1 is coded as "hs1" in the input text file.

Even thought, config files are created per chromosome, these text files do not need to be chromosome specific, but include data for all chromosomes which contain at least one risk locus. 

### 1. highlights.txt
This file contains genomic regions of risk loci which are highlighted in blue on the ideogram (the most outer circle). The file should contain three columns like this.

```
chr    start      end
--------------------------
hs1    7739766    7801288
hs1    37086482   37261085
hs1    49339602   49814015
hs2    164033907  164083384
```

### 2. circos_regions.txt
This file contains genomic regions to plot. Note that these regions should be wider than regions in highlight.txt. This file is used to create second circle (inner layer) of ideogram. The file should contain three columns like this.

```
chr    start      end
--------------------------
hs1    5000000    9000000
hs1    32000000   40000000
hs1    47000000   52000000
hs2    162000000  166000000
```

### 3. circos_rsID.txt
This file contains rsID of the top SNPs in each risk locus which are labeled in the most outer later in the circos plot. By modifying this file, users can label custom rsIDs. The file should contain four columns like this.

```
chr    pos        pos+1      rsID
---------------------------------------
hs1    7790548    7790549    rs12137398
hs1    37200680   37200681   rs11576073
hs1    49339602   49339603   rs12747763
hs2    164072337  164072338  rs1018154
``` 

### 4. circos_genes.txt
This file contains genes mapped by eQTLs and/or chromatin interactions. By modifying this file, user can label custom genes. The id field distinguish genes which are mapped only by eQTL (id=0), only by chromatin interaction (id=1) and by both (id=2), and used for color coding. Id field is very flexible, it can be used not only color code but also font size, transparency and so on. By modifying id fields and config file, user can add another features.  
The file should contain five columns like this (id filed is optional for circos plot but to use config file from FUMA, it is required).

```
chr    start      end        symbol    id
---------------------------------------------
hs1    6694228    6761984    DNAJC11   id=1
hs1    7831329    7841492    VAMP3     id=2
hs1    75171170   75199092   CRYZ      id=0
hs2    148602086  148688393  ACVR2A    id=0    
```

### 5. circos_snps.txt
This file contains P-value of SNPs which are used for manhattan plot on the most outer layer in the circos plot. The file downloaded from FUMA only contains SNPs with P-value < 0.05 and further filtered to top 50,000 SNPs if there are more than 50,000 SNPs per chromosome. The id field represent the highest r2 to one of the independent significant SNPs; id=1 (r2>0.8), 2 (r2>0.6), 3 (r2>0.4), 4 (r2>0.2) 5 (r2<=0.2 or SNPs not in LD with any of independent significant SNPs). Again, by modifying id field, user can customize features of manhattan plot such as color and size.  
The file should contain five columns like this (id filed is optional for circos plot but to use config file from FUMA, it is required).

```
chr    pos        pos+1      -log10 P  id
---------------------------------------------
hs1    7741874    7741875    5.23679   id=1
hs1    7742501    7742502    5.29722   id=1
hs1    37086482   37086483   6.60871   id=1
hs1    37087090   37087091   5.17373   id=2    
```

### 6. eqtl_links.txt
This file contains eQTLs which are used for gene mapping filtered based on user-defined parameters (tissue types and P/Q value). Since in the circos plot created by FUMA does not contain tissue type information, unique pairs of SNP-gene are recoded in the file. If there are more than 10,000 unique eQTLs per chromosome, only top 10,000 eQTLs (sorted by P-value) are recoded. The file should contain six columns like this.

```
chr(snp) pos(snp)  pos(snp)+1 chr(gene) start(gene) end(gene)
-------------------------------------------------------------
hs1      784658    7784659    hs1       7831329     7841492
hs1      174058592 174058593  hs1       173872947   173886516
hs1      174062372 174062373  hs1       173872947   173972947
```

### 7. ci_links.txt
This file contains chromatin interactions whic hare used for gene mapping filtered based on user-defined parameters (tissue types and FDR). Like eQTLs, the circos plot created by FUMA does not contain tissue type information, unique interactions are recoded in the file. If there are more than 10,000 unique chromatin interactions per chromosome, only top 10,000 interactions (sorted by FDR) are recoded. The file should contain six columns like this.

```
chr1   start1     end1     chr2   start2     end2
-----------------------------------------------------
hs1    7760001    7800000  hs1    7800001    7840000
hs1    7800001    7840000  hs1    6720001    6760000
hs1    7760001    7800000  hs1    7960001    8000000
```

## Create input files using FUMA results
To recreate input text files from FUMA results with different parameters (such as number of SNPs/links to plot), `prepare_circos_inputs.py` provides several options. The script is available under "scripts" folder in this repository.

### 1. Dependency
Please make sure that you installed all the following python packages.
* sys
* os
* subprocess
* re
* pandas
* numpy
* math
* argparse
* time

### 2. Required files and directory structure
To run the script, several files need to be downloaded from FUMA. Please make sure that you have all required files under the correct directory.

```
configdir
    |-- base.conf
indir
    |-- GenomicRiskLoci.txt
    |-- snps.txt
    |-- gene.txt
    |-- eqtl.txt (optional)
    |-- ci.txt (optional)
```
When eqtl.txt or ci.txt does not exist in the input file directory, the script return a warnings but still complete a task. In that case, the circos plot will not include links. 

### 3. Parameters
```
usage: prepare_circos_inputs.py [-h] [--configdir CONFIGDIR] [--indir INDIR]
                                [--outdir OUTDIR] [--sumstats SUMSTATS]
                                [--delim DELIM] [--chrcol CHRCOL]
                                [--poscol POSCOL] [--pcol PCOL]
                                [--chrom CHROM] [--max-N-snps MAX_N_SNPS]
                                [--max-snp-p MAX_SNP_P]
                                [--max-N-links MAX_N_LINKS]

optional arguments:
  -h, --help            show this help message and exit
  --configdir CONFIGDIR
                        (Required) Directory of base.conf file.
  --indir INDIR         Directory of text files downloded from FUMA. Use
                        'configdir' if not provided.
  --outdir OUTDIR       Directory of output files. Use 'configdir' if not
                        provided.
  --sumstats SUMSTATS   Path to GWAS summary statistics file. If not provided,
                        only SNPs in the text file downloaded from FUMA will
                        be used.
  --delim DELIM         Delimiter of GWAS summary statistics. Default is tab.
  --chrcol CHRCOL       Header name of chromosome column in the sumstats file.
                        Mandatory if --sumstats argument is given.
  --poscol POSCOL       Header name of SNP position column in the sumstats
                        file. Mandatory if --sumstats argument is given.
  --pcol PCOL           Header name of P-value column in the sumstats file.
                        Mandatory if --sumstats argument is given.
  --chrom CHROM         Chromosome index to create circos plot. All
                        chromosomes with at least one risk locus will be
                        processed by default. Multiple chromosomes can be
                        specified separated by comma (e.g. --chrom 1,3,6).
  --max-N-snps MAX_N_SNPS
                        The maximum number of SNPs per plot. Default is
                        50000.
  --max-snp-p MAX_SNP_P
                        The maximum P-value of SNPs to plot. Default is 0.05.
  --max-N-links MAX_N_LINKS
                        The maximum number of links (eQTLs/chromatin
                        interactions) to plot. Default is 10000.
```

### 4. Execute script
When all the input files and base.conf file are located under the same directory and execute with default parameters,
```
python prepare_circos_inputs.py --configdir <directory>
```

Note that, by default only SNPs in "snps.txt" file are used that means only SNPs which are in LD with one of the independent significant SNPs. To include other SNPs from the original summary statistics, specify --sumstats flag. The summary statistics file can be plain text file or gziped file. When --sumstats flag is provided, three other flags for column names are required (--chrcol, --poscol and --pcol, case sensitive). The delimiter of summary statistics file can be also specified byt --delim flag.

The following example is for summary statistics which is single space delimited, and include maximum of 150,000 SNPs per chromosome.
```
python prepare_circos_inputs.py --configdir <directory> --sumstats /path/to/sumstats.txt.gz --chrcol CHR --poscol BP --pcol P --delim ' ' --max-N-snps 150000
```

### 5. Outputs
When --outdir flag is specified, all output files are stored under the specified directory, otherwise in the same directory as --configdir. 

```
outdir
    |-- highlights.txt
    |-- circos_regions.txt
    |-- circos_rsID.txt
    |-- circos_genes.txt
    |-- circos_snps.txt
    |-- eqtl_links.txt
    |-- ci_links.txt
    |-- circos_chr[1-23].conf (for each chromosome)
```

### 6. Create circos plot
To create circos plot, please make sure that all required config files and circos input files are located in the same directory. In addition to the files listed in outdir above, housekeeping.conf, ticks.conf and indeogram.conf are required to be located in the outdir. Otherwise, circos uses the default config files from the default location (under the directory of circos software).

```
circos --conf circos_chrN.conf -outputfile circos_chrN
```