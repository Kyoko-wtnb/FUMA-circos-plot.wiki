### 1. Modify gene labels
By default, all genes which are mapped by eQTLs and/or chromatin interactions are labels in the circos plot. This can cause too much genes which are overlapped with outer layers as shown below (A). For publication, it's nice to fix this.

One solution is to reduce the number of genes by selected genes which are more interesting (B). This can be easily done by filtering genes from "circos_genes.txt" file. If you want to create new separate file, please change the name of file in the "circos_chr[1-23].conf" file.

Another solution is to expand the space between outer and inner chromosome ideogram (C). This can also be modified in the "circos_chr[1-23].conf" file. 

However, in this case, the inner space for links of eQTLs and chromatin interactions will be small. To avoid this, simply making the font size small might be the option (D).

![](https://github.com/Kyoko-wtnb/FUMA-circos-plot/bulb/master/images/gene_labels.png)

To change file name or font size of gene labels.
```
circos_chrN.conf
------------------------------------
91	<plot>
92		type = text
93		color = vvdblue
94		file = circos_genes.txt ### change the file name when you created a new file with filtering genes
95
96		r0 = 0.75r
97		r1 = 1.25r
98
99		orientation = out
100		label_size = 28 ### change here to make the font small 
101		label_font = condensed
102		show_links = yes
103		links_thickness = 4p
104		link_color = grey
105
106		label_snuggle = yes
107		max_snuggle_distance = 1r
108
```

To make space between outer and inner chromosome ideogram larger.
```
circos_chrN.conf
------------------------------------
25	<highlight>
26		file=circos_regions.txt
27		r1 = 0.5r ### default 0.75
28		r0 = 0.47r ### default 0.72
29		fill_color = chr1_a4
30		stroke_color = grey
31		stroke_thickness = 2
32	</highlight>
33	<highlight>
34		file=highlights.txt
35		r1 = 0.5r ### default 0.75
36		r0 = 0.47r ### default 0.72
37		fill_color = chr14
38	</highlight>
------------------------------------
91	<plot>
92		type = text
93		color = vvdblue
94		file = circos_genes.txt
95
96		r0 = 0.5r ### default 0.75
97		r1 = 1.25r
------------------------------------
127	<link>
128		file = ci_links.txt
129		ribbon = yes
130		radius = 0.47r ### default 0.72
131		bezier_radius = 0.1r
132		thickness = 1
133		color = orange_a4
134		stroke_color = orange
135		stroke_thickness = 2
136	</link>
137	<link>
138		file = eqtl_links.txt
139		radius = 0.47r ### default 0.72
140		bezier_radius = 0.3r ### default 0.5, this needs to be less than radius
141		thickness = 1
142		color = green_a2
143	</link>
```

### 2. Change colors
Here, color coding of SNPs and genes are described. Please refer circos tutorial for colors of other features.   In the circos plot created by FUMA, color of genes and SNPs are defined by id filed and specified at <rules> fields in circos_chr[1-23].conf file. To change color, modify both id field in the input text files (circos_snps.txt and circos_genes.txt) and rules of config file.

```
circos_chrN.conf
------------------------------------
42	<plot>
43		type = scatter
44		stroke_thickness = 1
45		file = circos_snps.txt
46		color = gvar
47		glyph = circle
48		glyph_size=10
49		max = 13
50		min = 0
51		r1 = 1.45r
52		r0 = 1.1r
53		<axes>
54			<axis>
55				color = lgrey
56				thickness = 1
57				spacing = 0.1r
58				y1 = 13
59				y0 = 0
60			</axis>
61		</axes>
62		<rules> ### color-coding for SNPs
63			<rule>
64				condition = var(id) == 1
65				color = acen
66			</rule>
67			<rule>
68				condition = var(id) == 2
69				color = orange
70			</rule>
71			<rule>
72				condition = var(id) == 3
73				color = green
74			</rule>
75			<rule>
76				condition = var(id) == 4
77				color = iblue
78			</rule>
79		</rules>
80	</plot>
------------------------------------
91	<plot>
92		type = text
93		color = vvdblue
94		file = circos_genes.txt
95
96		r0 = 0.75r
97		r1 = 1.25r
98
99		orientation = out
100		label_size = 28
101		label_font = condensed
102		show_links = yes
103		links_thickness = 4p
104		link_color = grey
105
106		label_snuggle = yes
107		max_snuggle_distance = 1r
108
109		<rules> ### color-coding for genes
110			<rule>
111				condition = var(id) == 0
112				color = green
113			</rule>
114			<rule>
115				condition = var(id) == 1
116				color = orange
117			</rule>
118			<rule>
119				condition = var(id) == 2
120				color = acen
121			</rule>
122		</rules>
123	</plot>
```

### 3. Plot a specific locus
To create a circos plot with a specific locus, chromosome regions can be modified in the circos_chr[1-23].conf file.

By default, regions which does not contain any SNPs, genes or links (eQTLs or chromatin interactions) are excluded from ideogram by specifying "chromosome_breaks".
```
circos_chr1.conf
------------------------------------
11  karyotype   = data/karyotype/karyotype.human.txt
12  chromosomes_units           = 1000000
13  chromosomes_display_default = no
14
15  chromosomes = hs1
16  chromosomes_breaks = chromosomes_breaks = -hs1:0-47;-hs1:52-69;-hs1:80-94;-hs1:100-108;-hs1:111-174;-hs1:181-200;-hs1:205-) ### regions to exclude
```

To plot a specific region, modify "chromosome" and remove (or comment out) "chromosome_breaks". The following example will plot chromosome 1 47Mb - 52Mb.
```
circos_chr1.conf
------------------------------------
15  chromosomes = hs1:47-52 ### specify a region to plot (Mb)
16  #chromosomes_breaks = chromosomes_breaks = -hs1:0-47;-hs1:52-69;-hs1:80-94;-hs1:100-108;-hs1:111-174;-hs1:181-200;-hs1:205-)
```

There is no need to filter input text files since data outside the specified region will be automatically excluded by circos (thought, circos will return warnings).

### 4. Plot multiple chromosomes
Risk loci on multiple chromosome can be easily plot on the same plot. To do so, combine "chromosome" and "chromosome_breaks" into one file. In the following example, chromosome 1 and 2 are combined.

```
circos_chr1.conf
------------------------------------
15  chromosomes = hs1
16  chromosomes_breaks = -hs1:0-47;-hs1:52-69;-hs1:80-94;-hs1:100-108;-hs1:111-174;-hs1:181-200;-hs1:205-)
```
```
circos_chr2.conf
------------------------------------
15  chromosomes = hs2
16  chromosomes_breaks = -hs2:1-23;-hs2:27-57;-hs2:65-141;-hs2:144-180;-hs2:182-209;-hs2:217-)
```
```
circos_chr1_2.conf
------------------------------------
15  chromosomes = hs1;hs2
16  chromosomes_breaks = -hs1:0-47;-hs1:52-69;-hs1:80-94;-hs1:100-108;-hs1:111-174;-hs1:181-200;-hs1:205-);-hs2:1-23;-hs2:27-57;-hs2:65-141;-hs2:144-180;-hs2:182-209;-hs2:217-)
```

![](https://github.com/Kyoko-wtnb/FUMA-circos-plot/bulb/master/images/circos_chr1_2.png)

### 5. Plot more SNPs or links
By default, maximum number of points and links are limited to 150,000 and 100,000 in housekeeping.conf file. When there are more data and it's desired to plot more, the maximum number of data can be modified. Note that increasing the maximum numbers might take long time to create circos plot.

```
housekeeping.conf
------------------------------------
218  max_ticks            = 5000
219  max_ideograms        = 200
220  max_links            = 100000 ### The number of maximum links (per track)
221  max_points_per_track = 150000 ### The number of maximum SNPs
```
