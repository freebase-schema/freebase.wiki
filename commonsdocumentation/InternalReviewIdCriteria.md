## Table of Contents

1. [Music Release](#wiki-musicrelease)

<a name="musicrelease">

## Music Release

**[[/music/release|http://www.freebase.com/music/release]]**

### Features for establishing identity relationships

* ***title_match***: There is a *title_match* if the titles of the music release or their aliases on both the sources match. Some music release titles may have been re-released with a different name.

* ***release_date_match***: There is a *release_date_match* if the albums’ release date listed in Freebase property /music/release/release_date (Release Date) matches with the release date on the other source. Sometimes the match may be approximate such that only month and years match.

* ***running_time_match***: There is a *running_time_match* if the album’s running time (the length of this release in seconds) listed in Freebase property /music/release/length (Running Time) matches with the running time on the other source. The other source will usually have the times in minutes/hours. Hence it may need to be converted to seconds. Also sometimes match may be approximate such that the running times on both sources vary by a few seconds or minutes.

* ***label_match***: There is a *label_match* if the label (the record company label which issued this release) listed in Freebase property /music/release/label (Label) matches with the label on the other source.

* ***track_list_match***: There is a *track_list_match* if all the tracks listed in Freebase property /music/release/track (Track) matches with the tracks on the other source.

* ***release_of_match***: There is a *release_of_match* if the release’s  album listed in Freebase property /music/release/album (Release of) matches with the album on the other source.

* ***producers_match***: There is a *producers_match* if at least one of the album’s producers listed on Freebase property /music/release/producers (Producers) matches with the producers on the other source.

* ***engineers_match***: There is an *engineers_match* if at least one of the album’s engineers listed on Freebase property /music/release/engineers (Engineers) matches with the engineers on the other source.

* ***format_match***: There is a *format_match* if the music release format listed in Freebase property /music/release/format matches with the release format on the other source. Usually formats may be abbreviated such as CD vs Compact Disk, or LP vs LP record. 

* ***region_match***: There is a *region_match* if the music release region listed in Freebase property /music/release/region matches with the region on the other source. It should be an exact match. For ex: Japan vs Asia or UK vs Europe would not be a match.

* ***catalog_number_match***: There is a *catalog_number_match* if the release catalog number listed in Freebase property /music/release/catalog_number (Catalog Number) matches *exactly* with the catalog number on the other source. 

### General guidelines for establishing identity between two Musical Releases
 Here are some typical patterns for determining identity of two music releases:

1. <a name="pattern26.1"></a> *title_match* and *release_date_match* and *format_match* and *region_match*
([Example 1](#wiki-example26.1))

2. <a name="pattern26.2"></a> *title_match* and *running_time_match* and *format_match* and *region_match*
([Example 2](#wiki-example26.2)) 

3. <a name="pattern26.3"></a> *title_match* and *label_match* and *format_match* and *region_match*
([Example 3](#wiki-example26.3)) 

4. <a name="pattern26.4"></a> *title_match* and *track_list_match* and *format_match* and *region_match*
([Example 4](#wiki-example26.4)) 

5. <a name="pattern26.5"></a> *title_match* and *release_of_match* and *format_match* and *region_match*
([Example 5](#wiki-example26.5)) 

6. <a name="pattern26.6"></a> *title_match* and *engineers_match* and *format_match* and *region_match*
([Example 6](#wiki-example26.6)) 

7. <a name="pattern26.7"></a> *title_match* and *producers_match* and *format_match* and *region_match*
([Example 7](#wiki-example26.7)) 

8. <a name="pattern26.8"></a> *title_match* and *format_match* and *format_match* and *region_match*
([Example 8](#wiki-example26.8)) 

10. <a name="pattern26.10"></a> *title_match* and *catalog_number_match*
([Example 10](#wiki-example26.10)) 


## Examples 

<br/><br/>
<a name="example26.1"/>
<a href="images/Example330musrelease.jpg" target="_blank">
<img src="images/Example330musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern26.1) Example 1: [[Permalink|http://www.cduniverse.com/search/xx/music/pid/1033047/a/Protection.htm]] Here the names of the music releases and the release dates (though vary by a few days) match on both the sources. Hence the music releases are identical. 

<br/><br/>
<a name="example26.2"/>
<a href="images/Example325musrelease.jpg" target="_blank">
<img src="images/Example325musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern26.2) Example 2: [[Permalink|http://www.last.fm/music/Sandesh+Shandilya/Ustad+&+The+Divas]] Here the names of the music releases and their running times match. Hence the releases are identical. 

<br/><br/>
<a name="example26.3"/>
<a href="images/Example326musrelease.jpg" target="_blank">
<img src="images/Example326musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern26.3) Example 3: [[Permalink|http://www.discogs.com/Dirtbombs-Ooey-Gooey-Chewy-Ka-Blooey/release/4794741]]  Here the names of the music releases and their labels match on both the sources. Hence the releases are identical.

<br/><br/>
<a name="example26.4"/>
<a href="images/Example329musrelease.jpg" target="_blank">
<img src="images/Example329musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern26.4) Example 4: [[Permalink|http://www.last.fm/music/Carly+Rae+Jepsen/%22Tug+of+War%22]] Here the names of the music releases and several of their tracks match on both the sources. Hence the muslc releases are identical

<br/><br/>
<a name="example26.5"/>
<a href="images/Example.jpg" target="_blank">
<img src="images/Example.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 5](#wiki-pattern26.5) Example 5: [[Permalink|]] 

<br/><br/>
<a name="example26.6"/>
<a href="images/Example327musrelease.jpg" target="_blank">
<img src="images/Example327musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 6](#wiki-pattern26.6) Example 6: [[Permalink|http://www.artistdirect.com/nad/store/artist/album/0,,4619075,00.html]] Here the names of the music releases and one of the engineers match on both the sources. Hence the music releases are identical.

<br/><br/>
<a name="example26.7"/>
<a href="images/Example328musrelease.jpg" target="_blank">
<img src="images/Example328musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 7](#wiki-pattern26.7) Example 7: [[Permalink|http://www.discogs.com/Shankar-Song-For-Everyone/release/1033734]] Here the names of the music releases and their producers match on both the sources. Hence the music releases are identical.

<br/><br/>
<a name="example26.8"/>
<a href="images/Examplemusrelease.jpg" target="_blank">
<img src="images/Examplemusrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 8](#wiki-pattern26.8) Example 8: [[Permalink|]]

<br/><br/>
<a name="example26.9"/>
<a href="images/Examplemusrelease.jpg" target="_blank">
<img src="images/Examplemusrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 9](#wiki-pattern26.9) Example 9: [[Permalink|]]  

<br/><br/>
<a name="example26.10"/>
<a href="images/Example333musrelease.jpg" target="_blank">
<img src="images/Example333musrelease.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 10](#wiki-pattern26.10) Example 10: [[Permalink|http://www.elusivedisc.com/WEEZER-WEEZER-BLUE-ALBUM-D-LTD-ED-180g-LP/productinfo/MFSL%201-390/]] Here the names of the music releases and their catalog numbers match. Hence the music releases are identical.  

 