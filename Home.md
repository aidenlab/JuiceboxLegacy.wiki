<img src="https://github.com/theaidenlab/juicebox/wiki/images/juicer_out.png" width=150 align=top/><a href="https://github.com/theaidenlab/juicebox/wiki/Creating-.hic-files-with-pre"><img src="https://github.com/theaidenlab/juicebox/wiki/images/pre.png" width=150/></a>
<a href="https://github.com/theaidenlab/juicebox/wiki/Extracting-data-from-.hic-files-with-dump"><img src="https://github.com/theaidenlab/juicebox/wiki/images/hic_files_live.png" width=150 /></a><img src="https://github.com/theaidenlab/juicebox/wiki/images/straw_out.png" width=150 align=right/><img src="https://github.com/theaidenlab/juicebox/wiki/images/juicebox_live.png" width=450 /><a href="https://github.com/theaidenlab/juicebox/wiki/Extracting-data-from-.hic-files-with-dump"><img src="https://github.com/theaidenlab/juicebox/wiki/images/feature_annotation_normal.png" width=150 /></a><a href="https://github.com/theaidenlab/juicebox/wiki/Extracting-data-from-.hic-files-with-dump"><img src="https://github.com/theaidenlab/juicebox/wiki/images/visualization_normal.png" width=150 /></a><a href="https://github.com/theaidenlab/juicebox/wiki/Extracting-data-from-.hic-files-with-dump"><img src="https://github.com/theaidenlab/juicebox/wiki/images/data_extraction_normal.png" width=150 /></a>

<table>
<tr><td><img src="https://github.com/theaidenlab/juicebox/wiki/images/juicer_out.png" width=150 align=top/></td><td><img src="https://github.com/theaidenlab/juicebox/wiki/images/pre.png" width=150/></td><td><img src="https://github.com/theaidenlab/juicebox/wiki/images/hic_files_live.png" width=150 /></td><td rowspan=2><img src="https://github.com/theaidenlab/juicebox/wiki/images/straw_out.png" width=150 align=right/></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>

1. [What is Juicebox?]()
2. [Juicebox Quick Start](#juicebox-quick-start)
3. [Juicebox Tools Quick Start](#juicebox-tools-quick-start)

# What is Juicebox?
Juicebox is analysis and visualization software for Hi-C experiments. Using Juicebox, you can
* visualize Hi-C experiments together with genes, other Seq data, two dimensional features (loops/domains), and more
* create your own .hic files from your own data to analyze and visualize
* explore published Hi-C experiments, via visualization or by extracting the contact map information
* automatically annotate peaks and contact domains 
* ...and more!

# Juicebox Quick Start 
1. Start by downloading Juicebox for [Windows](https://s3.amazonaws.com/hicfiles.tc4ga.com/public/Juicebox.exe), [Mac](https://s3.amazonaws.com/hicfiles.tc4ga.com/public/Juicebox.dmg), or simply the [jar](https://s3.amazonaws.com/hicfiles.tc4ga.com/public/Juicebox.jar). Also available [here](http://www.aidenlab.org/juicebox/).
2. Watch the video:

   <a href="http://www.youtube.com/watch?feature=player_embedded&v=xjNXyeUSfZM" target="_blank"><img src="http://img.youtube.com/vi/xjNXyeUSfZM/0.jpg" alt="Juicebox quick start video" width="400"  border="10" /></a>
3. Once you've successfully launched Juicebox, click File→Open to load a new Hi-C map. <img src="https://github.com/theaidenlab/juicebox/wiki/images/menu.png" alt="Menu" align=center>

   All of the Hi-C maps from our recent papers are available, as well as an archive of other published Hi-C experiments. Click Cell 2014→GM12878→in situ MboI→combined (4.9B) to open our largest map: the combined primary and replicate GM12878 library.

   <img src="https://github.com/theaidenlab/juicebox/wiki/images/allvsall.png" alt="All vs All">
4. Click on chromosome 17. This can be done either by selecting 17 x 17 below the Chromosome section on the toolbar and hitting the refresh button, or by clicking on chromosome 17 itself. Using the selector below Normalization, change the normalization to Balanced. Slide the resolution slider to 5 KB.
   
   <img src="https://github.com/theaidenlab/juicebox/wiki/images/juicebox3.png" alt="Chromosome 17">

5. Use your mouse to pan until your range is roughly 64,500 kb to 69,000 kb. Alternatively, in the Go panel, type 17:64500000-69000000 in both boxes and hit the refresh button. 

6. Now click Annotations in the menu bar and go to Load Basic Annotations. Select the Dataset Specific 2-D Features for this map. 

   <img src="https://github.com/theaidenlab/juicebox/wiki/images/annotations.png" alt="Annotations">
7. You will see a series of yellow boxes and cyan points loaded. The cyan points denote the exact peaks.

   <img src="https://github.com/theaidenlab/juicebox/wiki/images/domains_peaks.png" alt="Domains and peaks" align=center>
8. These are the contact domains and peaks that we found when analyzing this map. Now let's see what other annotations look like here. Go to the Annotations menu and click Load Basic Annotations again. Click on GM12878 and select the H3K36me3 track and the CTCF track. 

   <img src="https://github.com/theaidenlab/juicebox/wiki/images/basic.png" alt="Annotations menu">

9. You can line up what you see in the heat map with the tracks. Right click on the heat map and select Enable straight edge. Then move around on the map to see the features lined up with the tracks. 

   <img src="https://github.com/theaidenlab/juicebox/wiki/images/straight_edge.png" alt="Straight edge">
10. There are many more functions to explore in Juicebox -- enjoy!  Or try [our tutorial](Juicebox-tutorial) next.

# Juicebox Tools Quick Start
The command line tools are very powerful; they include the Arrowhead, HiCCUPS, and APA algorithms, as well as utilities for manipulating .hic files. This quick start guide shows you how to create a .hic file from your own data using the command line tools and how to extract a contact map. Check out the links to the right for more information.

1. Download the [Juicebox command line tools jar](http://hicfiles.s3.amazonaws.com/internal/juicebox_tools/8.5.16/juicebox_tools.7.0.jar)
Also available [here](http://www.aidenlab.org/commandlinetools/).
2. Download the [test data set](data/test.txt.gz)
3. Type 
    `java -jar juicebox_tools.7.0.jar pre data/test.txt.gz data/test.hic hg19`
  The format of the input txt.gz file is explained [here]().
4. A .hic file should be produced. In Juicebox, click File -> Open.. and then
    click the Local button at the bottom of the dialog. Navigate to the data/ 
    directory and click on test.hic
5. The file should load. Click on chromosome 1. Use the resolution slider to 
    go to 1Mb resolution (the resolution between 2.5Mb and 500Kb). 
6. To verify everything worked correctly, move your mouse until it hovers over
    the bin at 100mb x 100mb.
7. The hover text on the right should read:
      ```
      1:100,000,001-101,000,000
      1:100,000,001-101,000,000
      observed value = 410
      expected value = 339.504
      O/E = 1.208
      ```
8. To extract the data matrices from the .hic file, go to the command prompt.
9. Type:
      `java -jar juicebox_tools.7.0.jar dump observed KR data/test.hic 1 1 BP 2500000 chr1.txt`
10. The file chr1.txt contains the observed matrix of chromosome 1 with 
    KR (Balanced) normalization at 2.5Mb resolution.