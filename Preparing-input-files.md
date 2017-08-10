## File format
All input text files for circos plot does not contain header line and are single space separated plain text files. Example input files can be downloaded from FUMA web application or from "example" directory of this repository.

Since this circos plot uses human chromosome karyotype (hg19), chromosome is coded with prefix "hs". For example, chromosome 1 is coded as "hs1" in the input text file.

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


### 6. eqtl_links.txt

### 7. ci_links.txt

## Create input files using FUMA results
