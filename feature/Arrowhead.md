#Finding Contact Domains (Arrowhead)#

##Quick Description##

This is the usage that most users will likely use (more detailed usage [below](#detailed-usage)):
```
hiccups [-m matrixSize] [-c chromosome(s)] [-r resolution(s)] 
		<HiC file> <outputDirectory> 
```

Upon a successful run of HiCCUPS (depending on parameters used), the outputDirectory will contain something similar to:
```
.../outputDirectory/
.../outputDirectory/merged_loops (the final looplist - this is likely what you'll use)
.../outputDirectory/enriched_pixels_10000
.../outputDirectory/enriched_pixels_5000 (contains raw enriched pixels from GPU)
.../outputDirectory/fdr_thresholds_10000 
.../outputDirectory/fdr_thresholds_5000 (threshold values used to calculate enrichment)
.../outputDirectory/postprocessed_pixels_10000
.../outputDirectory/postprocessed_pixels_5000 (clustered pixels for each resolution)

```

###Examples###

```
arrowhead local/folder/HIC006.hic local/folder/contact_domains_list
```
This command will run Arrowhead on HIC006 at resolution 5 kB or 10 kB (depending on the map's resolution) and save all contact domains to the contact_domains_list file.

```
arrowhead https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined_30.hic contact_domains_list
```
This command will run Arrowhead at resolution 5kB on the GM12878 HiC map (high resolution) and save all contact domains to the contact_domains_list file. Note: these are the settings used to generate the official GM12878 contact domain list. 

Default parameters for arrowhead described [below](#defaults).

##Detailed Usage##
```
arrowhead [-c chromosome(s)] [-m matrix size] [-r resolution] 
		[-k normalization (NONE/VC/VC_SQRT/KR)] <HiC file(s)> 
		<output_file> [feature_list] [control_list]
```

The required arguments are:
 
* &lt;HiC file(s)>: Address of HiC file which should end with ".hic". This is the file you would load into Juicebox. URLs or local addresses may be used. Running Arrowhead on MAPQ>30 and MAPQ>0 files generally gives comprable results.
* &lt;output_file>: Final list of all contact domains found by Arrowhead. Can be visualized directly in Juicebox as a [2D annotation](Annotations#adding-2d-annotations).

-- NOTE -- If you want to find scores for a feature and control list, both must be provided: 
* [feature_list]: Feature list of loops/domains for which block scores are to be calculated
* [control_list]: Control list of loops/domains for which block scores are to be calculated

The optional arguments are:

* `-c <String(s)>` Chromosome(s) on which Arrowhead will be run. The number/letter for the chromosome can be used with or without appending the "chr" string. Multiple chromosomes can be specified using commas (e.g. 1,chr2,X,chrY) 
* `-m <int>` Size of the sliding window along the diagonal in which contact domains will be found. Must be an even number as (m/2) is used as the increment for the sliding window. (Default 2000) 
* `-r <int>` resolution for which Arrowhead will be run. Generally, 5kB (5000) or 10kB (10000) resolution is used depending on the depth of sequencing in the HiC file(s). 
* `-k <NONE/VC/VC_SQRT/KR>` Normalizations (case sensitive) that can be selected. Generally, KR (Knight-Ruiz) balancing should be used when available. 

###Defaults###
Arrowhead uses the following parameters if optional flags are not provided.

Medium resolution maps: 
```
-c (all chromosomes) 
-m 2000 
-r 10000 
-k KR
```

High resolution maps: 
```
-c (all chromosomes) 
-m 2000 
-r 5000 
-k KR
```
