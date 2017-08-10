FUMA creates several text files and configs to create circos plots of manhattan plot, eQTLs and chromatin interactions.

### 1. How to get circos input and config files
Input text files and config files which are used to create circos plot on FUMA can be downloaded from FUMA SNP2GENE result page as shown below. Note that circos plot is only available when chromatin interaction mapping is performed.

![](https://github.com/Kyoko-wtnb/FUMA-circos-plot/blob/master/images/config_down.png)

### 2. Description of files
Text files
* _highlights.txt_  
This file contains information of genomic risk loci which are highlighted on chromosome ideogram in the circos plot.
* _circos_regions.txt_  
This file contains genomic regions which are plotted in the circos plot to create inner ideogram.
* _circos_rsID.txt_  
This file contains information of rsID of top SNPs of each risk locus.
* _circos_genes.txt_  
This file contains information of genes mapped by eQTL and/or chromatin interaction mapping. Note that genes mapped only by positional mapping are not included in the file downloaded from FUMA.
* _circos_snps.txt_  
This file contains information of SNPs which are in LD of one of the independent significant SNPs or other SNPs with P-value < 0.05. When there are more than 150,000 SNPs per chromosome, only top 150,000 SNPs (sorted by P-value) are included.
* _eqtl_links.txt_  
This file contains information of eQTLs used for eQTL mapping which are filtered based on user-defined parameters. In this file, tissue type information is not included.
* _ci_links.txt_  
This file contains information of chromatin interactions used for chromatin interaction mapping which are filtered based on user-defined parameters. In this file, tissue type information is not included.

Config files
* _housekeeping.conf_  
This file is same as the circos default housekeeping config file except the maximum number of data elements,. "max_links" and "max_points_per_track" are set at 100,000 and 150,000, respectively in the file downloaded from FUMA.
* _ticks.conf_  
This file contains configuration of ticks on ideogram.
* _ideogram.conf_  
This file contains configuration of ideogram.
* _circos_chrN.conf_  
This file is created for each chromosome which contains at least one risk locus. The file is same as "base.conf" under config directory in this repository but several parameters are replaced by chromosome specific values. Colors and other plot features can be specified in this file.