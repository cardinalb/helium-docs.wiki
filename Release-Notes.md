## Upcoming Release September 2019 1.19.09.XX
** NEW FEATURE:** Added support for visualizing female and male parents. The three-column input format defaults to first parent female and second male. If this is not desired then the feature can be toggled off from the toolbar.

** NEW FEATURE:** Added support for changing the colour of the background for the main visualization. You are now no longer stuck with the default white/grey gradient.

** NEW FEATURE:** The colour for edges of male, female and unknown parents can be changed under settings.

** BUG FIX:** There was a problem with larger pedigrees when trying to export to PDF format. The export resulted in an empty PDF file. This was caused by insufficient RAM available to Helium when exporting. In order to try and fix this, you can now choose to export at a lower quality setting in the settings->export menu. By default, this is set at 1 but can be reduced to 0.5 if you are having problems exporting data or 2 if you want very high-quality output.

## Current Release March 2018 1.18.03.15
**NEW FEATURE:** Added new pedigree format to bring in line with Germinate output formats. The new format is experimental and allows the line, parent and parent type (male or female) to be defined. The parent type is not yet used but will be developed in future releases.

## Previous Release August 2017 1.17.08.14
The August 2017 release of Helium includes a number of new features and bug fixes to improve stability and functionality.

**NEW FEATURE:** Added feature to be able to turn on and off phenotype and remember the last one that was selected so that when you turn the feature on after selecting a phenotype the nodes will change to include the text. This wasn’t quite working as expected before.

**UPDATE:** Input files are now case sensitive. Line names are displayed exactly how they appear in input files but search function is not case sensitive.

**NEW FEATURE:** You can now choose if you want to zoom when you click on a node. The option is under 'Settings' then 'Zoom on click'

**NEW FEATURE:** You can now choose the shapes for normal graph nodes within Helium under the 'Settings' then 'Node Settings'

**NEW FEATURE:** You can now choose the shapes for intermediate graph nodes within the Helium interface under 'Settings' then 'Node Settings'

**BUG FIX:** Intermediate node labels were not behaving properly, they have been chastised.

**NEW FEATURE:** Font size increased when sizing nodes based on pedigree contribution so that the font is a little larger by default.

**BUG FIX:** Intermediate crosses now use the signature 'ic_' instead of just 'ic' This was to prevent users non-capitalisation of lines starting with ic being read as intermediate lines.

**NEW FEATURE:** Quantitative data now works. Values sort as they should. Data should be loaded with phenotype_name=q in header file otherwise sorting won’t be as expected.

**NEW FEATURE:** We now have a German and Polish translation of Helium, some bits need updating but we are almost there!

**NEW FEATURE:** Local view now centres in display and auto resizes to fit entire local pedigree into the display. You can still resize using your mouse wheel!

**BUG FIX:** One of our staff got his name in the credits twice, this is now resolved :-)

**FEATURE PULL:** Export to PDF has temporarily been removed. We will include this back in the next release but there have been a number of technical issues with this feature that we would like to iron out before letting people loose on it. Sorry!

**BUG FIX:** Changing node shape removes colour coding. - This has now been fixed. You can change the node shape and maintain colour coding of nodes based on phenotype.

**BUG FIX:** Changing node shape does not trigger local view update which it should. This has now been fixed.

**NEW FEATURE:** sized based on pedigree contribution changes nodes back to circles.

## Previous Release June 2016 1.16.06.06
The June Helium release brings a number of new features and includes a change to the phenotype data input format. These changes exist alongside current formats so no changes are required to your data files. We have also started to use the optional .helium extension for Helium input files.
UPDATE: This latest version (1.16.06.06) fixes a small bug which meant the colour coding was not working correctly. Other than that it is identical to 1.16.06.02.

## New Features
Use of .helium file extension. This is in preparation for a more detailed input file format and project format.

Phenotype input format now slightly changed to allow definition of categorical data (c), numerical data (n) and quantitative data (q). This allows for more efficient colour coding of characters. These are assigned in the input file but tagging the phenotype name with =c, =q or =n, for example plant_height=q or row_type=c in the phenotype file header. An example of this new format is available in Example Datasets.

    #input=PHENOTYPE
    Line     Habit=c     RL Start=n     Yield=q     Market=c

Internationalization support. Helium can now be translated into different languages. The initial release will include English and German. We would be more than happy if users were interested in translating Helium into additional languages. 

The interface language is changed from within Helium from the 'Help -> Interface Language' menu. Changes are propagated when Helium is next opened.

New colour schemes for colour coding phenotypic data. We have now included a number of predefined colour schemes for colouring imported phenotypic data. There are two classes, quantitative and qualitative. Quantitative palettes handle phenotypes tagged with =n and =q (see above) and qualitative palettes those tagged with =c. Future releases will allow user-defined palettes. To change colour schemes select the 'Colour Scheme' tab from the 'Settings' tab on the left-hand side panel within Helium.

Contact email is now helium@hutton.ac.uk.

Minor bug fixes to PDF output.

Node sizing is now relative to the number of outgoing edges from lines in your pedigree. This has the effect that even with a small number of outgoing edges nodes will be more prominently sized relative to others in the pedigree. Before there were counts which triggered sizing which never started until there were ~10 outgoing edges.

Intermediate lines (for which we do not know the crossing) can be identified in pedigree input files using the notation 'IC_' then a sequential number eg. 'IC_4'. These nodes are then represented as squares instead of circles and are reduced in size. An example of their use may be in a pedigree as follows:

    Line A = (Line B * Line C) * (Line D * Line E)

Our input file requires 'Line A' plus its 2 parents. (Line B * Line C) is now IC1 and (Line D * Line E) is now IC2. Remember input formats are tab delimited.

    IC_1       Line B     Line C
    IC_2       Line D     Line E
    Line A    IC_1        IC_2

The 12 generation limit in the 'Local View' panel is now removed. Users can either choose between 1-8 generations or remove the limit entirely to show all data available.

Double clicking on a pedigree definition file in .helium format will automatically load Helium with the pedigree definitions.

General minor bug fixes.

