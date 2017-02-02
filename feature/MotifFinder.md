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