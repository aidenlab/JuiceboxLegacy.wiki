<em>NOTE: the Juicer pipeline automatically builds the Hi-C maps and annotates
the features mentioned below. The additional documentation below is intended 
for advanced customization of Juicebox and Juicer command line tools.</em>


The Juicer postprocessing tools below require a valid <strong>.hic</strong> 
file and the Juicebox Command Line Tools jar.

Additional resources may be needed for some of the specific tools (e.g. CUDA and GPU for finding loops)

#Finding Contact Domains (Arrowhead)#
##Usage##
```
arrowhead [-c chromosome(s)] [-m matrix size] [-r resolution] [-k normalization (NONE/VC/VC_SQRT/KR)] <HiC file(s)> <output_file> [feature_list] [control_list]
```

The required arguments are:
 
* &lt;HiC file(s)>: Address of HiC file(s) which should end with ".hic". This is the file you will load into Juicebox. URLs or local addresses may be used. To sum multiple HiC Files together, use the '+' symbol between the addresses (no whitespace between addresses)<br>
* &lt;output_file>: Final list of all contact domains found by Arrowhead. Can be visualized directly in Juicebox as a 2D annotation.

-- NOTE -- If you want to find scores for a feature and control list, both must be provided: 
* [feature_list]: Feature list of loops/domains for which block scores are to be calculated
* [control_list]: Control list of loops/domains for which block scores are to be calculated

The optional arguments are:

* `-c <String(s)>` Chromosome(s) on which Arrowhead will be run. The number/letter for the chromosome can be used with or without appending the "chr" string. Multiple chromosomes can be specified using commas (e.g. 1,chr2,X,chrY) 
* `-m <int>` Size of the sliding window along the diagonal in which contact domains will be found. Must be an even number as (m/2) is used as the increment for the sliding window. (Default 2000) 
* `-r <int>` resolution for which Arrowhead will be run. Generally, 5kB (5000) or 10kB (10000) resolution is used depending on the depth of sequencing in the HiC file(s). 
* `-k <NONE/VC/VC_SQRT/KR>` Normalizations (case sensitive) that can be selected. Generally, KR (Knight-Ruiz) balancing should be used when available. 

Default settings of optional arguments: 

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

NOTE: Arrowhead will choose appropriate defaults for HiC files if no specifications are given

## Examples ##
```
arrowhead https://hicfiles.s3.amazonaws.com/hiseq/ch12-lx-b-lymphoblasts/in-situ/combined_30.hic contact_domains_list
```
This command will run Arrowhead on a mouse cell line HiC map (medium resolution) at resolution 10 kB and save all contact domains to the contact_domains_list file. These are the settings used to generate the official contact domain list on the ch12-lx-b-lymphoblast cell line.

```
arrowhead https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined_30.hic contact_domains_list
```
This command will run Arrowhead at resolution 5kB on the GM12878 HiC map (high resolution) and save all contact domains to the contact_domains_list file. These are the settings used to generate the official GM12878 contact domain list.

#Finding Chromatin Loops (HiCCUPS)#
##Usage##
```
hiccups [-m matrixSize] [-c chromosome(s)] [-r resolution(s)] [-k normalization (NONE/VC/VC_SQRT/KR)] [-f fdr] [-p peak width] [-i window] [-t thresholds] [-d centroid distances] <HiC file(s)> <outputLoopsList> 
```
The required arguments are: 

* &lt;HiC file(s)>: Address of HiC file(s) which should end with ".hic". This is the file you will load into Juicebox. URLs or local addresses may be used. To sum multiple HiC Files together, use the '+' symbol between the addresses (no whitespace between addresses) 
* &lt;outputLoopsList>: Final list of all loops found by HiCCUPS. Can be visualized directly in Juicebox as a 2D annotation. By default, various values critical to the HICCUPS algorithm are saved as attributes for each loop found. These can be disabled using the suppress flag below. 

The optional arguments are: 
* `-m <int>` Maximum size of the submatrix within the chromosome passed on to GPU (Must be an even number greater than 40 to prevent issues from running the CUDA kernel). The upper limit will depend on your GPU. Dedicated GPUs should be able to use values such as 500, 1000, or 2048 without trouble. Integrated GPUs are unlikely to run sizes larger than 90 or 100. Matrix size will not effect the result, merely the time it takes for hiccups. Larger values (with a dedicated GPU) will run fastest. 
* `-c <String(s)>` Chromosome(s) on which HiCCUPS will be run. The number/letter for the chromosome can be used with or without appending the "chr" string. Multiple chromosomes can be specified using commas (e.g. 1,chr2,X,chrY) 
* `-r <int(s)>` Resolution(s) for which HiCCUPS will be run. Multiple resolutions can be specified using commas (e.g. 25000,10000,5000). Due to the nature of DNA looping, it is unlikely that loops will be found at lower resolutions (i.e. 50kB or 100kB) IMPORTANT: if multiple resolutions are used, the flags below can be configured so that different parameters are used for the different resolutions. 
* `-k <NONE/VC/VC_SQRT/KR>` Normalizations (case sensitive) that can be selected. Generally, KR (Knight-Ruiz) balancing should be used when available. 
* `-f <int(s)>` FDR values actually corresponding to max_q_val (i.e. for 1% FDR use 0.01, for 10%FDR use 0.1). Different FDR values can be used for each resolution using commas. (e.g "-r 5000,10000 -f 0.1,0.15" would run HiCCUPS at 10% FDR for resolution 5000 and 15% FDR for resolution 10000) 
* `-p <int(s)>` Peak width used for finding enriched pixels in HiCCUPS. Different peak widths can be used for each resolution using commas. (e.g "-r 5000,10000 -p 4,2" would run at peak width 4 for resolution 5000 and peak width 2 for resolution 10000) 
* `-i <int(s)>` Window width used for finding enriched pixels in HiCCUPS. Different window widths can be used for each resolution using commas. (e.g "-r 5000,10000 -p 10,6" would run at window width 10 for resolution 5000 and window width 6 for resolution 10000) 
* `-t <floats>` Thresholds for merging loop lists of different resolutions. Four values must be given, separated by commas (e.g. 0.02,1.5,1.75,2). These thresholds (in order) represent: > threshold allowed for sum of FDR values of the horizontal, vertical, donut, and bottom left filters (an accepted loop must stay below this threshold) > threshold ratio that both the horizontal and vertical filters must exceed > threshold ratio that both the donut and bottom left filters must exceed > threshold ratio that at least one of the donut and bottom left filters must exceed 
* `-d <ints>` Distances used for merging nearby pixels to a centroid. Different distances can be used for each resolution using commas. (e.g "-r 5000,10000 -d 20000,21000” would merge pixels within 20kB of each other at 5kB resolution and within 21kB at 10kB resolution. 

Defaults: 

Medium resolution maps: 
```
-m 512 
-c (all chromosomes) 
-r 10000 
-k KR 
-f .1 
-p 2 
-i 5 
-t 0.02,1.5,1.75,2 
-d 20000,20000,50000 
```

High resolution maps: 
```
-m 512 
-c (all chromosomes) 
-r 5000,10000 
-k KR 
-f .1,.1 
-p 4,2 
-i 7,5 
-t 0.02,1.5,1.75,2 
-d 20000,20000,50000
```

##Examples##
NOTE: HICCUPS will choose appropriate defaults for HiC files if no specifications are given

```
hiccups HIC006.hic all_hiccups_loops
```

This command will run HiCCUPS on HIC006 and save all found loops to the all_hiccups_loops files 

```
hiccups -m 500 -r 5000,10000 -f 0.1,0.1 -p 4,2 -i 7,5 -d 20000,20000,0 -c 22 HIC006.hic all_hiccups_loops
```

This command will run HiCCUPS on chromosome 22 of HIC006 at 5kB and 10kB resolution using the following values: 
* >5kB: fdr 10%, peak width 4, window width 7, and centroid distance 20kB 
* >10kB: fdr 10%, peak width 2, window width 5, and centroid distance 20kB 
The resulting loop list will be merged and saved as all_hiccups_loops. Note that these are values used for generating the GM12878 loop list

# Aggregate Peak Analysis (APA)#
##Usage##
```
apa [-n minval] [-x maxval] [-w window] [-r resolution(s)] [-c chromosome(s)] [-k NONE/VC/VC_SQRT/KR] <HiC file(s)> <PeaksFile> <SaveFolder> 
```
The required arguments are: 

* &lt;HiC file(s)>: Address of HiC file(s) which should end with ".hic". This is the file you will load into Juicebox. URLs or local addresses may be used. To sum multiple HiC Files together, use the '+' symbol between the addresses (no whitespace between addresses) 
* &lt;PeaksFile>: List of peaks in standard 2D feature format (chr1 x1 x2 chr2 y1 y2 color ...) 
* &lt;SaveFolder>: Working directory where outputs will be saved 

The optional arguments are: 
* `-n <int>` minimum distance away from the diagonal. Used to filter peaks too close to the diagonal. Units are in terms of the provided resolution. (e.g. -n 30 @ resolution 5kB will filter loops within 30*(5000/sqrt(2)) units of the diagonal) 
* `-x <int>` maximum distance away from the diagonal. Used to filter peaks too far from the diagonal. Units are in terms of the provided resolution. (e.g. -n 30 @ resolution 5kB will filter loops further than 30*(5000/sqrt(2)) units of the diagonal) 
* `-w <int>` width of region to be aggregated around the specified loops (units of resolution) 
* `-r <int(s)>` resolution for APA; multiple resolutions can be specified using commas (e.g. 5000,10000) 
* `-c <String(s)>` Chromosome(s) on which APA will be run. The number/letter for the chromosome can be used with or without appending the "chr" string. Multiple chromosomes can be specified using commas (e.g. 1,chr2,X,chrY) 
* `-k <NONE/VC/VC_SQRT/KR>` Normalizations (case sensitive) that can be selected. Generally, KR (Knight-Ruiz) balancing should be used when available. 

Default settings of optional arguments: 
```
-n 30 
-x (infinity) 
-w 10 
-r 25000,10000 
-c (all chromosomes) 
-k KR
```

##Examples##
```
apa HIC006.hic all_loops.txt results1
```

This command will run APA on HIC006 using loops from the all_loops files and save them under the results1 folder. 

```
apa https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined.hic all_loops.txt results1 
```

This command will run APA on the GM12878 primary+replicate map using loops from the all_loops files and save them under the results1 folder. 

```
apa -r 10000,5000 -c 17,18 HIC006.hic+HIC007.hic all_loops.txt results 
```

This command will run APA at 50 kB resolution on chromosomes 17 and 18 for the summed HiC maps (HIC006 and HIC007) using loops from the all_loops files and save them under the results folder

# Finding DNA Motifs for Loops (MotifFinder)#
##Usage##
```
motifs <genomeID> <bed_file_dir> <looplist> [custom_global_motif_list]
```

The required arguments are: 

* &lt;genomeID>: Example hg19 or hg38
* &lt;bed_file_dir> File path to a directory which contains two folders: "unique" and "inferred". These folders should contain a combination of RAD21, SMC3, and CTCF BED files. By intersecting these 1D tracks, the strongest peaks will be identified. Unique motifs generally use a more stringent combination of BED files than inferred motifs.
* &lt;looplist>: List of peaks in standard 2D feature format (chr1 x1 x2 chr2 y1 y2 color ...)


Optional arguments:
* [custom_global_motif_list]: Motif list output using FIMO format (by default, Juicer will attempt to find the file from an online repository)

##Examples##
Assuming the following file structure is present:

/path/to/local/bed/files/unique/CTCF.bed

/path/to/local/bed/files/unique/RAD21.bed

/path/to/local/bed/files/unique/SMC3.bed

/path/to/local/bed/files/inferred/CTCF.bed

```
motifs hg19 /path/to/local/bed/files gm12878_hiccups_loops.txt hg_19_custom_motif_list.txt
```
This command will find motifs from hg_19_custom_motif_list.txt for the loops in gm12878_hiccups_loops.txt and save them to gm12878_hiccups_loops_with_motifs.txt. The CTCF, RAD21, and SMC3 BED files will be used together (i.e. intersected) to find unique motifs. Just the CTCF track will be used to infer best motifs.