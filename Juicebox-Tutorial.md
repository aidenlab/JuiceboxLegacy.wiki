# Tutorial #

## Getting Oriented ##

<img src="images/guide/juicebox1.png" width="100%" title="Juicebox map loaded" />
1. **Main menu**.  From the *File* menu, you can open maps, load control maps, see dataset metrics, and export an image. From the *Annotations* menu, you can load one dimensional and two dimensional features and see them alongside the Hi-C map. From the *Bookmarks* menu, you can save your location to load it again later.														
2. **Toolbar**.  Select chromosomes, switch between Observed, Observed/Expected, Control, and other views, adjust normalization, change the resolution, fine-tune the color range, or go to a specific location in the map.
3. **Heat map**.  This is where the heat maps load.  You can pan by grabbing the map with the mouse and moving; double-clicking zooms in.  You can also zoom in by holding down ALT key and drawing a box around a region of interest.									
4. **Mini Map**.  You can see where you are within a chromosome at any time from the mini map. You can move the transparent square in the mini map to quickly change the main map.													
5. **Information pane**.  When the mouse moves over the heat map, the text in the pane is updated with information about the specific Hi-C pixel.  When features are loaded on the map, detailed information about them appears here.

## Loading Maps ##

* From the *File* menu, clicking *Open* or *Open Control* will bring up a list of all of the Hi-C maps from our publications, including	<a href="http://www.cell.com/cell/abstract/S0092-8674(14)01497-4">our Cell paper</a>, as well as extant datasets from other labs (the Hi-C Data Archive).
																<img src="images/guide/filemenu.png" class="centered"  title="File menu" />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img  class="centered" src="images/guide/open_file.png" title="Open file menu" /><br>
																Click on the folders to find maps within that cell type.  Double-clicking on the name of a map will load it.  Alternatively, you can either click the button *Open MAPQ &gt; 0*, or select the arrow next to the button and you'll see the option to *Open MAPQ &gt; 30*.
																You can select multiple maps to load by holding down the Ctrl key or Apple key, or by holding down the Shift key and selecting a series.
																The maps will be summed together when loaded.

You can load a local file that lives on your hard drive using the *Local* button, or load from URL using the *URL* button.  You can also type the name of the map to jump directly to its location in the menu; for example, typing "HIC030" will reveal its location within the folders so you can then double click without navigating further.
																* Load a control map after opening a map if you wish to see one map divided by another; more on this in the [Exploring the Data] section.  
																<li>
																	When choosing to load a HiC file under the Open File menu, you will notice a text box in the bottom right corner of the Open window. This is a case-sensitive search filter that allows you to search for HIC files by name or number. If a file contains the string that you search, a file path will be opened and the matching text will be highlighted in red. You are also able to search for multiple files by separating your searches with commas. If there is a match for the other files that you search for, the text will be highlighted in other colors.<br>
																	<img width=275 height=119 class="centered" src="images/guide/multisearch.png" alt="pic of search/multi search"/>
																</li>
																<li> The <i>Open Recent</i> menu will be populated with the maps you've opened most recently.</li>
																<li>Once you've loaded a map, <i>Show Dataset Metrics</i> displays statistics about the map.  The <i>About Library</i> tab contains information about how the experiment was conducted.  The <i>Statistics</i>
																	tab contains quality control statistics you can use to judge the quality of the library (see our Supplemental Materials for more).<br>
																	<img src="images/guide/about.png" width="45%" title="About tab" /> <img src="images/guide/stats.png" width="45%" title="Statistics tab" /><br>
																	The next tabs are different graphs with other ways to visualize the statistics.  The <i>Pair Type</i> graph has each pair type versus how far apart they are.  The <i>Restriction</i> tab contains the distance from the closest restriction enzyme site.  The <i>Intra vs Distance</i> is a cumulative sum of the reads versus the distance between them.  The <i>MapQ</i> tab is a histogram of the reads at different MapQ thresholds. <br>
																	<img src="images/guide/graph1.png" width="45%" title="Pair type tab" />
																	<img src="images/guide/restriction.png" width="45%"  title="Restriction tab" /> <img src="images/guide/intra.png" width="45%"  title="Intra vs Distance tab" /> <img src="images/guide/mapq.png" width="45%"  title="MapQ tab" />
																</li>
																<li>Export the map as an image by selecting <i>Export Image</i>.  You can choose where to save it and at what size.</li>
															</ul>
														
## Loading Annotations ##

															<ul>
																<li>
																	<strong>Load basic annotations</strong><br>
																	Make sure you have a Hi-C map open.
																	From the <i>Annotations</i> menu, click <i>Load Basic Annotations...</i>
																	<br>
																	<img width=227 height=96 src="images/navigation/image002.png" class="centered" alt=""/>
																	<br>
																	A pop up window titled <i>Available Features</i> will appear.
																	<br>
																	<img width=411 height=357 src="images/navigation/image004.png" class="centered" alt=""/>
																	<br>
																	Check the required feature(s) and press "OK".
																	<br>
																	The new annotation will be downloaded to your Juicebox viewer and displayed above and to
																	the left of the main map window. Note that some annotations, like the gene track are clickable,
																	showing more information.
																	<br>
																	In order to remove the annotation, right click on the track, and select "Remove track",
																	or you can also repeat the steps above and uncheck the annotation(s) you want to remove.
																	Additional annotations include:
																	<br>
																	<center>
																		<div class="row">
																			<div class="col-md-6">
																				<br>
																				Gene reference:<br>
																				<img width=434 height=55 src="images/navigation/image006.png" alt=""/>
																			</div>
																			<div class="col-md-6">
																				<br>
																				Coverage annotation:<br>
																				<img width=434 height=70 src="images/navigation/image008.png" alt=""/>
																			</div>
																		</div>
																		<div class="row">
																			<div class="col-md-6">
																				<br>
																				GM12878 CTCF orientation annotation:<br>
																				<img width=434 height=135 src="images/navigation/image010.png" alt=""/>
																			</div>
																			<div class="col-md-6">
																				<br>
																				Eigenvector:<br>
																				<img width=434 height=87 src="images/navigation/image012.png" alt=""/>
																			</div>
																		</div>
																	</center>
																	<br>
																</li>
																<li>
																	<strong>Loading 1D Tracks</strong>
																	<br>
																	You can also load you your own bed or wig track files.
																	From the <i>Annotations</i> menu, click <i>Load Basic Annotations...</i>
																	<img width=411 height=357 class="centered" src="images/navigation/image014.png" alt=""/>
																	<br>
																	Click <i>Add 1D...</i>. A file explorer window will open.
																	Select your track file. The new track file name will appear in <i>Available Features</i> menu.
																	Click "OK" to show your track.<br>
																	In case of an unsupported file format, the following error will be displayed:
																	<br>
																	<img width=434 height=125 class="centered" src="images/navigation/image016.png" alt=""/>
																	<br>
																</li>
																<li>
																	<strong>Adding 2D annotations</strong><br>
																	Some of the annotations in Juicebox are marked on the main map.
																	An example is available in the <i>GM2878 in situ MBOI primary + replicate</i> map. After opening this map, a "Data-set specific 2D features" annotations are available in the annotations menu. Use the <code>F2</code> key to toggle the visibility of 2D annotations.
																	<br>
																	In order to create your own 2D annotation files, simply follow the following file format:
																	<br>
																	<br>
																	chr1   x1         x2         chr2   y1         y2         color     comment<br>
																	chrX   85000000   89000000   chrX   85000000   89000000   0,255,0   My green region<br>
																	chrX   90000000   99100000   chrX   90000000   99100000   0,0,255   My blue region<br>
																	<br>
																	Saving the example as a text file and loading to Juicebox will show the following result:
																	<br>
																	<img width=224 height=216 class="centered" src="images/navigation/image018.png" alt=""/>
																	<br>
																	Note:
																	<br>
																	1. Make sure your chromosome names are the same as the ones that appear in the Hi-C map.<br>
																	2. Keep the header line.<br>
																	3. The file is tab delimited.<br>
																</li>
																<li>
																	<strong>Custom Annotations</strong><br>
																	<br>
																	You can also create custom data-specific 2D annotations to visualize peaks and domains.
																	In order to create a custom annotation, open a Juicebox map (<i>GM2878 in situ MBOI primary + replicate</i>, for example) and hold the shift key over a region of the map.
																	A moving cross-hairs will appear as you move the mouse.
																	<br>
																	<img width=428 height=300 class="centered" src="images/navigation/crosshairs.png" alt="">
																	<br>
																	In order to create a custom 2D annotation for a particular region of interest, hover the mouse over a region of the map that is enriched higher compared to the surrounding area.
																	By clicking on this region, a small box will appear on both sides of the diagonal line indicating the successful annotation.
																	<br>
																	<img width=428 height=300 class="centered" src="images/navigation/pointannotation.png" alt="">
																	<br>
																	To create a custom annotation for a broader region, hold the shift key and use the mouse to again create the moving cross hairs. Click and drag the mouse to highlight a square around the area that is to be annotated. A green rectangle will appear and border the region of interest.
																	If you annotate close to the diagonal, the annotation will auto-capture the region as a square.
																	<br>
																	<img width=428 height=300 class="centered" src="images/navigation/rectangle.png" alt="">
																	<img width=428 height=300 class="centered" src="images/navigation/square.png" alt="">
																</li>
																<li>

																	<strong>Load ENCODE tracks</strong><br>
																	<br>
																	You can also use Juicebox to display ENCODE tracks.
																	From the <i>annotations</i> menu, click <i>Load Basic Annotations...</i>
																	<img width=218 height=93 class="centered" src="images/navigation/image020.png" alt="">
																	<br>
																	Click <i>Load ENCODE Tracks</i>. The <i>Encode Production Data</i> screen will appear:
																	<img width=434 height=387 class="centered" src="images/navigation/image022.png" alt="">
																	<br>
																	You can use free text to search through any of the track fields, or scroll through the tracks list.
																	Check the required ENCODE track(s) and click "Load" to load the data.
																	A track will be added to top and left of the main map.
																	<img width=435 height=67 class="centered" src="images/navigation/image024.png" alt=""/>
																	<br>
																</li>
																<li>
																	<strong>Configure tracks</strong><br>
																	With some tracks, you can change basic appearance.
																	Right click on a track and select <i>Configure track...</i>.
																	<img width=209 height=81 class="centered" src="images/navigation/image026.png" alt=""/>
																	<br>
																	A new screen will appear, where you can change track Name, Min/Max values Scale, and
																	colors for positive and negative values.
																	<img width=245 height=222 class="centered" src="images/navigation/image028.png" alt=""/>
																</li>
															</ul>

## Custom Annotations ##
													
															<ul>
																<li>
																	<strong>Creating Hand Annotations</strong><br>
																	You can also create custom data-specific 2D annotations to visualize peaks and domains. In order to create a custom annotation, open a Juicebox map (GM2878 in situ MBOI primary + replicate, for example) and hold the shift key over a region of the map. A moving cross-hairs will appear as you move the mouse.<br><br>
																	In order to create a custom 2D annotation for a particular region of interest, hover the mouse over a region of the map that is enriched higher compared to the surrounding area. Hold the shift key and use the mouse to again create the moving cross hairs. Click and drag the mouse to highlight a square around the area that is to be annotated. A green rectangle will appear and border the region of interest. If you annotate close to the diagonal, the annotation will snap the corners of the annotation onto the diagonal.
																</li>
																<li>
																	<strong>Editing Annotations</strong>
																	<br>
																	Annotations can be edited within Juicebox. Users can adjust an annotation's position, delete it, change its color, or add a text attribute to document any interesting features. Hand annotations can be edited directly, following the directions below. Loaded 2D annotations can also be edited by copying them to hand annotations. To do this, load a basic 2D annotation, then go to Annotations > 2D Annotations > Copy to Hand Annotations. The loaded annotation can now be edited as a hand annotation.
																	<br>
																</li>
																<li>
																	<strong>Adjusting Size</strong><br>

																	<br>
																	<br>
																	To adjust the size of the annotation, hover over the upper lefthand or lower righthand corner, inside of the annotation.
																	<br>
																	<br>
																	<img width=428 height=300 class="centered" src="images/custom/1.png" alt="">
																	<br>
																	<br>
																	Click and drag the corner to the desired size. Release the mouse to create the change.
																	<br>
																	<br>
																	<img width=428 height=300 class="centered" src="images/custom/2.png" alt="">
																	<br>
																	<br>
																</li>
																<li>
																	<strong>Adding/Changing Attributes</strong><br>

																	<br>
																	<br>
																	Attributes can be added to annotations to mark interesting features. For example, an attribute name could be "Feature Quality", and its value could be "Poor,""High," etc. To add an attribute, right click an annotation and go to Configure Feature > Change Attributes. An attribute can be added by entering a name, or descriptive category, and value. The attribute will be displayed as a part of the hover text on the righthand bar of the main window.
																	<br>
																	<br>
																	<img width=428 height=300 class="centered" src="images/custom/3.png" alt="">
																	<br>
																	<br>
																	To edit an attribute, right click an annotation, go to Configure Feature &lt; Change Attributes. The value of the attribute can now be changed, as shown below.
																	<br>
																	<br>
																	<img width=428 height=300 class="centered" src="images/custom/4.png" alt="">
																	<br>
																	<br>

																</li>
																<li>
																	<strong>Changing Color </strong><br>

																	<br>
																	<br>
																	The color of an annotation can be changed by right clicking an annotation and going to Configure Feature > Change Color.
																	<br>
																	<br>

																</li>
																<li>
																	<strong>Deleting</strong><br>

																	<br>
																	<br>
																	Individual annotations can be deleted by right clicking an annotation and going to Configure Feature > Delete. The last added annotation can also be removed by going to Annotations > Hand Annotations > Undo Annotation, or by pressing "Z," the shortcut key.
																	<br>
																	<br>

																</li>
																<li>
																	<strong>Exporting Hand Annotations</strong><br>

																	<br>
																	<br>
																	A set of hand annotations can be exported by going to Annotations > Hand Annotations > Export... <br><br>Exported annotations can be loaded as a basic 2D annotation, by selecting the file by going to Annotations > Load Basic Annotations... > Add 2D...
																	<br>
																</li>
															</ul>
								
## Exploring the Data ##
														
															<ul>
																<li>
																	<strong>Navigating the map</strong><br>
																	<ul>
																		<li>
																			<b>Chromosome drop down menu</b><br>
																			In order to show different location on the map, use the chromosome selector on the top right
																			size of the menu bar.
																			<img width=218 height=176 class="centered" src="images/navigation/image030.png" alt=""/>
																			<br>
																			Select both chromosomes for x and y axis, and click on the purple refresh arrows to load.
																		</li>
																		<li>
																			<b>Mini-Map</b><br>
																			You can also navigate the map by clicking on the birds-view map on the right side of the screen.
																		</li>
																		<li>
																			<b>Choose Zoom Area</b><br>
																			You can use <code>alt</code> key + <code>click</code> and drag on the main map to draw a rectangle.
																			Release the mouse to complete your selection. The map will zoom into the selected area.
																		</li>
																		<li>
																			<b>Resolution slider</b><br>
																			Use the resolution selector to choose zoom level. Alternatively, double-click on any area
																			in the main map to zoom in.
																		</li>
																		<li>
																			<b>Goto Box</b><br>
																			Use the <i>Goto Box</i> in the upper left corner, and choose a position for the X and Y axis.
																			The Format is<br>
																			<center>
																				chr:x1-x2:[BP Resolution]<br>
																				chr1:39500001-39750000:250000
																			</center>
																			<br>
																			The Resolution is optional. You can also right-click in the heat map and select copy position
																			to clipboard. This will save the current position in the <i>Goto Box</i>. You can also search for a human
																			or mouse gene using its official symbol (e.g. <strong>HOXC9</strong>).

																		</li>
																		<li>
																			<b>Superzoom</b><br>
																			You can enlarge a region while locking the resolution by using the lock button in the resolution menu.
																			Do this by pressing the lock button, and then selecting a region using the <code>alt</code> key while dragging
																			the mouse. The map will zoom in on the selected region, but will not change the resolution.
																		</li>
																	</ul>
																	<br>
																</li>
																<li>
																	<strong>Compare maps and annotations</strong><br>
																	<ul>
																		<li>
																			<b>Control Map</b>
																			After opening a Hi-C map, load a second Hi-C map as a control to compare features in the two maps.
																			From the <i>File</i> menu, click <i>Open control...</i> and select a second map from the list.
																			The title of Juicebox will now show both the names of map and the control loaded.
																			<br>
																			Using the <i>Show</i> menu, select <i>Observed</i> to show the main map.
																			<br>
																			Using the <i>Show</i> menu, select <i>Control</i> to show the control map.
																			<br>
																			Using the <i>Show</i> menu, select <i>Observed/Control</i> to show differences between the maps.
																			<br>
																			You can also use the <code>F1</code> key to switch between the observed main map and the control map.
																		</li>
																		<li>
																			<b>Multiple Maps</b><br>
																			You can open multiple Juicebox windows simultaneously to compare regions. Juicebox also supports location and
																			resolution syncronization between the open windows.
																			<ul>
																				<li>
																					<b>Continuous Sync</b><br>
																					Open a second session of Juicebox, and open a map. Arrange the maps side by side and choose a position
																					on one of the maps. Right click the main map, and select <i>Continuous Sync</i>. The two Juicebox sessions
																					will show the same position. The second map will track the location in the first map until the
																					<i>Continuous Sync</i> option is toggled off.
																				</li>
																				<li>
																					<b>Single Sync</b><br>
																					If you are only interested in a single synchronization between the two maps, right-click the map and
																					select <i>Single Sync</i>. This will cause the second Juicebox session to reposition to the location
																					of the first, but will not continuosly sync with the first session.
																				</li>
																			</ul>
																		</li>
																		<li>
																			<b>Straight edge</b><br>
																			Use the straight edge to highlight current mouse positions on the map and annotations. Right click
																			on the main map, and select <i>Straight Edge</i> to toggle the feature on and off.
																			<img width=227 height=270 class="centered" src="images/navigation/image034.png" alt=""/>
																		</li>
																		<li>
																			<b>Freeze hover text, copy</b>
																			While the mouse hovers over the heat map, information about the position and map features appears
																			in the information pane on the right side. In order to freeze that pane and copy the information,
																			right click and toggle the <i>Freeze Hover Text</i> option.
																			<img width=266 height=165 class="centered" src="images/navigation/image036.png" alt=""/>
																			Use the mouse to select the text in the information pane, and copy the data to the clipboard.
																			<img width=218 height=205 class="centered" src="images/navigation/image038.png" alt=""/>
																		</li>
																	</ul>
																	<br>
																</li>
																<li>
																	<strong>Change Data Views</strong><br>
																	<ul>
																		<li>
																			<b>O/E, Pearson, Expected</b><br>
																			From the menu bar, select the <i>Show</i> scroll down menu. Besides the default <i>Expected</i> view,
																			you can also display additional options.
																			<br>
																			The <i>Expected</i> view shows the expected reference map - increasing distance between loci
																			decreases contact frequency.
																			<br>
																			The <i>Observed/Expected</i> view shows contacts as a ratio of the observed value map to the
																			the expected reference map.
																			<br>
																			The <i>Pearson</i> view shows patterns of correlation between loci.
																		</li>
																		<li>
																			<b>Color slider</b><br>
																			Use the left and right handles of the color slider to set the minimum and maximum values for the map
																			color range respectively. Use the <code>+</code>/<code>-</code> buttons to increase or
																			decrease the overall slider range.
																			<img width=218 height=76 class="centered" src="images/navigation/image040.png" alt=""/>
																			<br>
																			You can also click the <i>Color Range</i> label to set the minimum and maximum values using a
																			dialog box.
																			<img width=146 height=144 class="centered" src="images/navigation/image042.png" alt="">
																			<br>
																			Setting the values will adjust the color saturation of the heat map with in-between color values
																			linearly interpolated. As an example, this would recalibrate the color range values:
																			<div class="row">
																				<center>
																					<div class="col-sm-6">
																						before<br>
																						<img width="100%" class=centered src="images/navigation/image044.png" alt=""/>
																					</div>
																					<div class="col-sm-6">
																						after<br>
																						<img width="100%" class=centered src="images/navigation/image046.png" alt=""/>
																					</div>
																				</center>
																			</div>
																		</li>
																		<li>
																			<b>Normalizations</b><br>
																			The normalization tool gives you the option to choose between different balancing algorithms used
																			to to remove known biases from the Hi-C matrix. Depending on the map viewed, different balancing
																			options are presented. We recommend using <i>Balanced</i> - the Knight-Ruiz balancing algorithm.
																			<br>
																			<center><img width=182 height=149 src="images/navigation/image048.png" alt=""></center>
																			<br>
																			For more information, read the supplemental materials of the
																			<a href="http://www.cell.com/cell/abstract/S0092-8674(14)01497-4">2014 Cell paper</a>.
																		</li>
																	</ul>
																</li>
															</ul>
													
## Bookmarks ##
													
															<b>Loading Location</b><br>
															You can use the Bookmarks menu to save and restore location and resolution data. Select <i>Bookmarks</i>
															and choose <i>Save current location</i>. A pop up window will appear and ask for a name to associate
															with the position. Enter a description for the new bookmark. Choosing <i>Restore saved location</i>
															will then navigate immediately to the location and resolution in the current map. The location can
															also be opened in another map. Saved location are kept in registry and can be used after restarting Juicebox.
															<br>
															<img width=275 height=119 class="centered" src="images/navigation/image032.png" alt=""/>
														</p>
														<p style="padding-bottom:25px;">
															<b>Save State</b><br>
															Under the Bookmarks menu, there is an option to Save current state which allows you to save your current workspace, or state, in Juicebox. A <em>state</em> includes the loaded HiC map, matrix type, location, normalization, loaded tracks, etc.<br>
															<img width=275 height=119 class="centered" src="images/state/1.png" alt="Pic of bookmark menu/save current state option"/><br><br>
															You have the option to reload these states by going to the Restore previous states option under the Bookmarks tab, which will be filled with a list of your saved states.
															<br><br>
															<img width=275 height=119 class="centered" src="images/state/2.png" alt="pic of restore previous states"/>
															<br>
															Upon clicking the Save current state option, you will be prompted to select a name for your current state. If a state with that name already exists, you have the option to rename it or to overwrite it.
															<br>
															<img width=275 height=119 class="centered" src="images/state/3.png" alt="pic of yes/no pane for overwrite"/>
															<br>
															Under the Bookmarks tab, there are options Export Saved States and Import States From File which allow you to share your “saved states” with other Juicebox users.
															<br>
															<img width=275 height=119 class="centered" src="images/state/4.png" alt="pic of import/export option"/>
															<br>When exporting a file, you can choose what to name your file and where to save it. You can share your states with others through E-mail, Dropbox, etc.<br><br>
															In order to import a file of saved states that someone has shared with you, click on Import States From File. When you go under the Restore previous states menu, it will be filled with a list of the valid states that the person has shared with you. If you import a file of states, but you already have states saved in your Juicebox, they will be exported to a file called <em>OriginalSavedStates.xml</em> <br>
														