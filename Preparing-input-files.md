## File format
All input text files for ciros plot does not contain header line. Example input files can be downloaded from FUMA web application or from "example" directory of this repository.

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
hs2    174058592  174898715
```

### 2. circos_regions.txt
This file contains genomic regions to plot. Note that these regions should be wider than regions in highlight.txt. This file is used to create second circle (inner layer) of ideogram. The file should contain three columns like this.

```
chr    start      end
--------------------------
hs1    5000000    9000000
hs1    32000000   40000000
hs1    47000000   52000000
hs2    170000000  178000000
```

### 3. circos_rsID.txt

### 4. circos_genes.txt

### 5. circos_snps.txt

### 6. eqtl_links.txt

### 7. ci_links.txt

## Create input files using FUMA results
