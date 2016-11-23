# Tutorial #
  * [Getting Oriented](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#getting-oriented)  
  * [Loading Maps (the File menu)](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#loading-maps-the-file-menu)
    * [Open](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#open) 
    * [Filtering by name](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#filtering_by_name)  
    * [Recent maps](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#recent_maps)  
    * [Dataset metrics](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#dataset_metrics) 
    * [Export data](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#export_data) 
  * [Loading Annotations (Annotations menu)](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#loading-annotations-annotations-menu) 
    * [Load basic annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#loading-basic-annotations)  
    * [Loading 1D Tracks](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#loading-1d-tracks)
    * [Adding 2D annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#adding-2d-annotations)
    * [Custom Annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#custom-annotations)
    * [Load ENCODE tracks](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#load-encode-tracks)
    * [Configure tracks](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#configure-tracks)
  * [Editing Annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#editing-annotations)
    * [Adjusting Size](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#adjusting-size)
    * [Adding/Changing Attributes](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#adding-changing-attributes)
    * [Changing Color](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#changing-color)
    * [Deleting](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#deleting)
    * [Exporting Hand Annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#exporting-hand-annotations)
  * [Exploring the Data](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#exploring-the-data)
    * [Navigating the map](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial# navigating-the-map)
    * [Compare maps and annotations](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#compare-maps-and-annotations)
    * [Multiple Maps](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#multiple-maps)
    * [Other functions](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#other-functions) 
    * [Change Data Views](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#change-data-views)
  * [Bookmarks](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#bookmarks)
    * [Loading Location](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#loading-location)
    * [Save State](https://github.com/theaidenlab/juicebox/wiki/Juicebox-Tutorial#save-state)


## Getting Oriented ##
<img src="images/guide/juicebox1.png" width="100%" title="Juicebox map loaded" />

1. **Main menu**.  From the *File* menu, you can open maps, load control maps, see dataset metrics, and export an image. From the *Annotations* menu, you can load one dimensional and two dimensional features and see them alongside the Hi-C map. From the *Bookmarks* menu, you can save your location to load it again later.														

2. **Toolbar**.  Select chromosomes, switch between Observed, Observed/Expected, Control, and other views, adjust normalization, change the resolution, fine-tune the color range, or go to a specific location in the map.

3. **Heat map**.  This is where the heat maps load.  You can pan by grabbing the map with the mouse and moving; double-clicking zooms in.  You can also zoom in by holding down ALT key and drawing a box around a region of interest.									

4. **Mini Map**.  You can see where you are within a chromosome at any time from the mini map. You can move the transparent square in the mini map to quickly change the main map.													

5. **Information pane**.  When the mouse moves over the heat map, the text in the pane is updated with information about the specific Hi-C pixel.  When features are loaded on the map, detailed information about them appears here.

## Loading Maps (the File menu) ##
### Open ###
From the *File* menu, clicking *Open* or *Open Control* will bring up a list of all of the Hi-C maps from our publications, including <a href="http://www.cell.com/cell/abstract/S0092-8674(14)01497-4">our Cell paper</a>, as well as extant datasets from other labs (the Hi-C Data Archive).

<img  class="centered" src="images/guide/open_file.png" title="Open file menu" /><br>																<img src="images/guide/filemenu.png" class="centered"  title="File menu" />
																Click on the folders to find maps within that cell type.  Double-clicking on the name of a map will load it.  Alternatively, you can either click the button *Open MAPQ &gt; 0*, or select the arrow next to the button and you'll see the option to *Open MAPQ &gt; 30*.
																You can select multiple maps to load by holding down the Ctrl key or Apple key, or by holding down the Shift key and selecting a series.
																The maps will be summed together when loaded.

You can load a local file that lives on your hard drive using the *Local* button, or load from URL using the *URL* button.  
																Load a control map after opening a map if you wish to see one map divided by another; more on this in the (#Exploring_the_Data)[Exploring the Data] section.

### Filtering by name ###

When choosing to load a HiC file under the Open File menu, you will notice a text box in the bottom right corner of the Open window. This is a case-sensitive search filter that allows you to search for HIC files by name or number. If a file contains the string that you search, a file path will be opened and the matching text will be highlighted in red. You are also able to search for multiple files by separating your searches with commas. If there is a match for the other files that you search for, the text will be highlighted in other colors.
<img width="100%" class="centered" src="images/guide/multisearch.png" alt="pic of search/multi search"/>

### Recent maps ###

The *Open Recent* menu will be populated with the maps you've opened most recently.

### Dataset metrics ###
Once you've loaded a map, *Show Dataset Metrics* displays statistics about the map.  The *About Library* tab contains information about how the experiment was conducted.  The *Statistics* tab contains quality control statistics you can use to judge the quality of the library (see the Supplemental Materials of <a href="http://www.cell.com/cell/abstract/S0092-8674(14)01497-4">our Cell paper</a> for more).

<img src="images/guide/about.png" width="49%" title="About tab" /> <img src="images/guide/stats.png" width="49%" title="Statistics tab" />  The next tabs are different graphs with other ways to visualize the statistics.  The *Pair Type* graph has each pair type versus how far apart they are.  The *Restriction* tab contains the distance from the closest restriction enzyme site.  The *Intra vs Distance* is a cumulative sum of the reads versus the distance between them.  The *MapQ* tab is a histogram of the reads at different MapQ thresholds. 

<img src="images/guide/graph1.png" width="45%" title="Pair type tab" />																<img src="images/guide/restriction.png" width="45%"  title="Restriction tab" /> 
<img src="images/guide/intra.png" width="45%"  title="Intra vs Distance tab" /> 
<img src="images/guide/mapq.png" width="45%"  title="MapQ tab" />

### Export data ###

Export data from the map by selecting *Export Data*.  You can choose what to export and where to save it.  For big, dense matrices, this could take a long time.

## Loading Annotations (Annotations menu) ##

### Load basic annotations ###

Make sure you have a Hi-C map open. From the *Annotations* menu, click *Load Basic Annotations...*

<img width=227 height=96 src="images/navigation/image002.png" class="centered" alt=""/>
A pop up window titled *Available Features* will appear.

<img width=411 height=357 src="images/navigation/image004.png" class="centered" alt=""/>

Check the required feature(s) and press "OK". The new annotation will be downloaded to your Juicebox viewer and displayed above and to the left of the main map window. Note that some annotations, like the gene track, are clickable, showing more information.  

In order to remove the annotation, right click on the track, and select "Remove track", or you can also repeat the steps above and uncheck the annotation(s) you want to remove.

Additional annotations include:
<center>
<br>Gene reference:<br>
<img width=434 height=55 src="images/navigation/image006.png" alt=""/>
<br>Coverage annotation:<br>																<img width=434 height=70 src="images/navigation/image008.png" alt=""/>											<br>GM12878 CTCF orientation annotation:<br>
<img width=434 height=135 src="images/navigation/image010.png" alt=""/>
<br>Eigenvector:<br>
<img width=434 height=87 src="images/navigation/image012.png" alt=""/>

###Loading 1D Tracks###
You can also load you your own bed or wig track files. From the *Annotations* menu, click *Load Basic Annotations...*

<img width=411 height=357 class="centered" src="images/navigation/image014.png" alt=""/>

Click *Add 1D...*. A file explorer window will open.  Select your track file. The new track file name will appear in *Available Features* menu. Click "OK" to show your track. In case of an unsupported file format, the following error will be displayed:

<img width=434 height=125 class="centered" src="images/navigation/image016.png" alt=""/>

###Adding 2D annotations###

Some of the annotations in Juicebox are marked on the main map. An example is available in the *GM2878 in situ MBOI primary + replicate* map. After opening this map, a "Data-set specific 2D features" annotations are available in the annotations menu. Use the `F2` key to toggle the visibility of 2D annotations.

In order to create your own 2D annotation files, simply follow the following file format:

```
chr1   x1         x2         chr2   y1         y2         color     comment
chrX   85000000   89000000   chrX   85000000   89000000   0,255,0   My green region
chrX   90000000   99100000   chrX   90000000   99100000   0,0,255   My blue region
```

Saving the example as a text file and loading to Juicebox will show the following result:

<img width=224 height=216 class="centered" src="images/navigation/image018.png" alt=""/>

Note:

1. Make sure your chromosome names are the same as the ones that appear in the Hi-C map.

2. Keep the header line.

3. The file is tab delimited.

###Custom Annotations###

You can also create custom data-specific 2D annotations to visualize peaks and domains. In order to create a custom annotation, open a Juicebox map (*GM2878 in situ MBOI primary + replicate*, for example) and hold the shift key over a region of the map. A moving cross-hairs will appear as you move the mouse.

<img width=428 height=300 class="centered" src="images/navigation/crosshairs.png" alt="">

In order to create a custom 2D annotation for a particular region of interest, hover the mouse over a region of the map that is enriched higher compared to the surrounding area. By clicking on this region, a small box will appear on both sides of the diagonal line indicating the successful annotation.	

<img width=428 height=300 class="centered" src="images/navigation/pointannotation.png" alt="">

To create a custom annotation for a broader region, hold the shift key and use the mouse to again create the moving cross hairs. Click and drag the mouse to highlight a square around the area that is to be annotated. A green rectangle will appear and border the region of interest.  If you annotate close to the diagonal, the annotation will auto-capture the region as a square.

<img width=428 height=300 class="centered" src="images/navigation/rectangle.png" alt="">
<img width=428 height=300 class="centered" src="images/navigation/square.png" alt="">

### Load ENCODE tracks###

You can also use Juicebox to display ENCODE tracks. From the *Annotations* menu, click *Load Basic Annotations...*

<img width=218 height=93 class="centered" src="images/navigation/image020.png" alt="">

Click *Load ENCODE Tracks*. The *Encode Production Data* screen will appear:

<img width=434 height=387 class="centered" src="images/navigation/image022.png" alt="">

You can use free text to search through any of the track fields, or scroll through the tracks list. Check the required ENCODE track(s) and click "Load" to load the data. A track will be added to top and left of the main map.

<img width=435 height=67 class="centered" src="images/navigation/image024.png" alt=""/>							

###Configure tracks###

With some tracks, you can change basic appearance. Right click on a track and select *Configure track...*.

<img width=209 height=81 class="centered" src="images/navigation/image026.png" alt=""/>	

A new screen will appear, where you can change track Name, Min/Max values Scale, and colors for positive and negative values.

<img width=245 height=222 class="centered" src="images/navigation/image028.png" alt=""/>

##Editing Annotations##

Annotations can be edited within Juicebox. Users can adjust an annotation's position, delete it, change its color, or add a text attribute to document any interesting features. Hand annotations can be edited directly, following the directions below. Loaded 2D annotations can also be edited by copying them to hand annotations. To do this, load a basic 2D annotation, then go to *Annotations* → *2D Annotations* → *Copy to Hand Annotations*. The loaded annotation can now be edited as a hand annotation.

###Adjusting Size###

To adjust the size of the annotation, hover over the upper lefthand or lower righthand corner, inside of the annotation.

<img width=428 height=300 class="centered" src="images/custom/1.png" alt="">

Click and drag the corner to the desired size. Release the mouse to create the change.

<img width=428 height=300 class="centered" src="images/custom/2.png" alt="">

###Adding/Changing Attributes###
Attributes can be added to annotations to mark interesting features. For example, an attribute name could be "Feature Quality", and its value could be "Poor,""High," etc. To add an attribute, right click an annotation and go to *Configure Feature* → *Change Attributes*. An attribute can be added by entering a name, or descriptive category, and value. The attribute will be displayed as a part of the hover text on the righthand bar of the main window.

<img width=428 height=300 class="centered" src="images/custom/3.png" alt="">

To edit an attribute, right click an annotation, go to *Configure Feature* → *Change Attributes*. The value of the attribute can now be changed, as shown below.

<img width=428 height=300 class="centered" src="images/custom/4.png" alt="">

###Changing Color ###

The color of an annotation can be changed by right clicking an annotation and going to *Configure Feature* → *Change Color*.

###Deleting###

Individual annotations can be deleted by right clicking an annotation and going to *Configure Feature* → *Delete*. The last added annotation can also be removed by going to *Annotations* → *Hand Annotations* → *Undo Annotation*, or by pressing "Z", the shortcut key.

###Exporting Hand Annotations###

A set of hand annotations can be exported by going to *Annotations* → *Hand Annotations* → *Export...* 

Exported annotations can be loaded as a basic 2D annotation, by selecting the file by going to *Annotations* → *Load Basic Annotations...* → *Add 2D...*

## Exploring the Data ##

### Navigating the map ###

**Chromosome drop down menu**

In order to show different location on the map, use the chromosome selector on the top right size of the menu bar.

<img width=218 height=176 class="centered" src="images/navigation/image030.png" alt=""/>

Select both chromosomes for x and y axis, and click on the purple refresh arrows to load.
																			**Mini-Map**

You can also navigate the map by clicking on the birds-view map on the right side of the screen.

**Choose Zoom Area**

You can use <code>alt</code> key + <code>click</code> and drag on the main map to draw a rectangle. Release the mouse to complete your selection. The map will zoom into the selected area.

**Resolution slider**

Use the resolution selector to choose zoom level. Alternatively, double-click on any area in the main map to zoom in.

**Goto Box**

Use the *Goto Box* in the upper left corner, and choose a position for the X and Y axis. The format is:
																			<center>
chr:x1-x2:[BP Resolution]<br>
chr1:39500001-39750000:250000
</center>

The Resolution is optional. You can also right-click in the heat map and select copy position
to clipboard. This will save the current position in the *Goto Box*. You can also search for a human or mouse gene using its official symbol (e.g. **HOXC9**).

<b>Superzoom</b>

You can enlarge a region while locking the resolution by using the lock button in the resolution menu. Do this by pressing the lock button, and then selecting a region using the <code>alt</code> key while dragging the mouse. The map will zoom in on the selected region, but will not change the resolution.

###Compare maps and annotations###

**Control Map**

After opening a Hi-C map, load a second Hi-C map as a control to compare features in the two maps. From the *File* menu, click *Open control...* and select a second map from the list. The title of Juicebox will now show both the names of map and the control loaded. Using the *Show* combo box, select *Observed* to show the main map. Using the *Show* combo box, select *Control* to show the control map. Pressing `F1` (or `fn F1`) will switch between Observed and Control mode.

Using the *Show* combo box, select *Observed/Control* to show differences between the maps.

###Multiple Maps###

You can open multiple Juicebox windows simultaneously to compare regions. Juicebox also supports location and resolution syncronization between the open windows.

**Continuous Sync**

Open a second session of Juicebox, and open a map. Arrange the maps side by side and choose a position on one of the maps. Right click the main map, and select *Continuous Sync*. The two Juicebox sessions will show the same position. The second map will track the location in the first map until the *Continuous Sync* option is toggled off.

**Single Sync**

If you are only interested in a single synchronization between the two maps, right-click the map and select *Single Sync*. This will cause the second Juicebox session to reposition to the location of the first, but will not continuously sync with the first session.

### Other functions ###
**Straight edge**
Use the straight edge to highlight current mouse positions on the map and annotations. Right click on the main map, and select *Straight Edge* to toggle the feature on and off.

<img width=227 height=270 class="centered" src="images/navigation/image034.png" alt=""/>

**Freeze hover text, copy**
While the mouse hovers over the heat map, information about the position and map features appears in the information pane on the right side. In order to freeze that pane and copy the information, right click and toggle the *Freeze Hover Text* option.		

<img width=266 height=165 class="centered" src="images/navigation/image036.png" alt=""/>

Use the mouse to select the text in the information pane, and copy the data to the clipboard.

<img width=218 height=205 class="centered" src="images/navigation/image038.png" alt=""/>

###Change Data Views###

**O/E, Pearson, Expected**

From the menu bar, select the *Show* combo box. Besides the default *Observed* view, you can also display additional options. 

The *Expected* view shows the expected reference map - increasing distance between loci decreases contact frequency.

The *Observed/Expected* view shows contacts as a ratio of the observed value map to the expected reference map.

The *Pearson* view shows patterns of correlation between loci.
																		**Color slider**

Use the left and right handles of the color slider to set the minimum and maximum values for the map color range respectively. Use the <code>+</code>/<code>-</code> buttons to increase or decrease the overall slider range.

<img width=218 height=76 class="centered" src="images/navigation/image040.png" alt=""/>

You can also click the <i>Color Range</i> label to set the minimum and maximum values using a dialog box.

<img width=146 height=144 class="centered" src="images/navigation/image042.png" alt="">

Setting the values will adjust the color saturation of the heat map with in-between color values linearly interpolated. As an example, this would recalibrate the color range values:

before:	

<img width="100%" class=centered src="images/navigation/image044.png" alt=""/>

after

<img width="100%" class=centered src="images/navigation/image046.png" alt=""/>

**Normalizations**

The normalization tool gives you the option to choose between different normalization algorithms used to remove biases from the Hi-C matrix. Depending on the map viewed, different normalization options are presented. We recommend using <i>Balanced</i> - the Knight-Ruiz balancing algorithm.

<center><img width=182 height=149 src="images/navigation/image048.png" alt=""></center>

For more information, read the supplemental materials of the <a href="http://www.cell.com/cell/abstract/S0092-8674(14)01497-4">2014 Cell paper</a>.

## Bookmarks ##
###Loading Location###
You can use the Bookmarks menu to save and restore location and resolution data. Select *Bookmarks* and choose *Save current location*. A pop up window will appear and ask for a name to associate with the position. Enter a description for the new bookmark. Choosing *Restore saved location* will then navigate immediately to the location and resolution in the current map. The location can also be opened in another map. Saved location are kept in registry and can be used after restarting Juicebox.

<img width=275 height=119 class="centered" src="images/navigation/image032.png" alt=""/>

###Save State###

Under the Bookmarks menu, there is an option to Save current state which allows you to save your current workspace, or state, in Juicebox. A *state* includes the loaded HiC map, matrix type, location, normalization, loaded tracks, etc.

<img width=275 height=119 class="centered" src="images/state/1.png" alt="Pic of bookmark menu/save current state option"/>

You have the option to reload these states by going to the Restore previous states option under the Bookmarks tab, which will be filled with a list of your saved states.

<img width=275 height=119 class="centered" src="images/state/2.png" alt="pic of restore previous states"/>

Upon clicking the Save current state option, you will be prompted to select a name for your current state. If a state with that name already exists, you have the option to rename it or to overwrite it.

<img width=275 height=119 class="centered" src="images/state/3.png" alt="pic of yes/no pane for overwrite"/>

Under the Bookmarks tab, there are options Export Saved States and Import States From File which allow you to share your “saved states” with other Juicebox users.

<img width=275 height=119 class="centered" src="images/state/4.png" alt="pic of import/export option"/>

When exporting a file, you can choose what to name your file and where to save it. You can share your states with others through E-mail, Dropbox, etc.

In order to import a file of saved states that someone has shared with you, click on Import States From File. When you go under the Restore previous states menu, it will be filled with a list of the valid states that the person has shared with you. If you import a file of states, but you already have states saved in your Juicebox, they will be exported to a file called *OriginalSavedStates.xml* 
