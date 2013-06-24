## Identity Criterion for Music Composition type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/music/composition|http://www.freebase.com/music/composition]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_ if the names of the music compositions or aliases on both the sources match. Some composition names may be displayed in their original language while some may use the English translation.

* _**composer_match**_ : There is a _composer_match_ if at least one of the composers listed in Freebase property /music/composition/composer (Composer) matches with the composers on the other source.

* _**lyricist_match**_ : There is a _lyricist_match_ if at least one of the composition lyricists listed in Freebase property /music/composition/lyricist (Lyricist) matches with the lyricists on the other source.

* _**includes_match**_ : There is an _includes_match_ if at least one of the smaller included compositions listed in Freebase property /music/composition/includes (Includes) matches with the compositions on the other source.

* _**part_of_match**_: There is a _part_of_match_ if at least one of the larger compositions that include this composition listed in Freebase property /music/composition/part_of (Part of) matches with the compositions on the other source.

* _**arrangements_match**_: There is an _arrangements_match_ if at least one of the composition arrangements listed in Freebase property /music/composition/arrangements (Arrangements) matches with the composition arrangements on the other source.

* _**recorded_versions_match**_: There is a _recorded_versions_match_ if at least one of the composition’s recorded versions listed in Freebase property /music/composition/recordings (Recorded versions) matches with the recorded versions on the other source.

* _**recorded_as_album_match**_: There is a _recorded_as_album_match_ if at least one of the composition’s recorded album listed in Freebase property /music/composition/recorded_as_album (Recorded as album) matches with the recorded albums on the other source.

* _**date_completed_match**_: There is a _date_completed_match_ if the composition’s completion date (year) listed in Freebase property /music/composition/date_completed (Date completed) matches with the composition completion date on the other source.

* _**place_composed_match**_: There is a _place_composed_match_ if the composition’s composed place (city, country) listed in Freebase property /music/composition/place_composed (Place(s) composed) matches with the composition composed place on the other source.

* _**date_of_first_performance_match**_: There is a _date_of_first_performance_match_ if the composition’s first performance date (year) listed in Freebase property /music/composition/date_of_first_performance (Date of first performance) matches with the first performance date on the other source.

* _**place_of_first_performance_match**_: There is a _place_of_first_performance_match_ if the composition’s first performance place (city, country) listed in Freebase property /music/composition/place_of_first_performance (Place of first performance) matches with the performance place on the other source.

### General guidelines for establishing identity between two Music Compositions
Here are some typical patterns for determining identity of music compositions:

1. <a name="pattern1"></a> _name_match_ and _composer_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _lyricist_match_. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and _date_completed_match_ and _place_composed_match_. ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> _name_match_ and _includes_match_. ([Example 4](#wiki-example4))
1. <a name="pattern5"></a> _name_match_ and _part_of_match_. ([Example 5](#wiki-example5))
1. <a name="pattern6"></a> _name_match_ and _arrangements_match_. ([Example 6](#wiki-example6))
1. <a name="pattern7"></a> _name_match_ and _recorded_versions_match_. ([Example 7](#wiki-example7))
1. <a name="pattern8"></a> _name_match_ and _recorded_as_album_match_. ([Example 8](#wiki-example8))
1. <a name="pattern9"></a> _name_match_ and _date_of_first_performance_match_ and _place_of_first_performance_match_ . ([Example 9](#wiki-example9))

### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example56.jpg" target="_blank">
 <img src="images/Example56.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://en.wikipedia.org/wiki/Wooden_Ships]] Here the names of the compositions and their composers match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example57.jpg" target="_blank">
 <img src="images/Example57.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://en.wikipedia.org/wiki/A_Dream_Within_a_Dream]] Here the names of the compositions and their lyricists match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example220composition.jpg" target="_blank">
 <img src="images/Example220composition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://en.vionto.com/show/me/Symphony+No.+1+%28Haydn%29]] Here the names of the compositions, their years of completion and the places where the compositions were composed, match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example4"></a>
<a href="images/Example198muscomposition.jpg" target="_blank">
 <img src="images/Example198muscomposition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://www.nonesuch.com/albums/nixon-in-china]] Here the names of the compositions and their included compositions match on both the sources. Hence the music compositions are identical.

<br/><br/>
<a name="example5"></a>
<a href="images/Example201muscomposition.jpg" target="_blank">
 <img src="images/Example201muscomposition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 5: [[Permalink|http://wicked.wikia.com/wiki/One_Short_Day]] Here the names of the compositions and the bigger compositions they are part of, match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example6"></a>
<a href="images/Example203muscomposition.jpg" target="_blank">
 <img src="images/Example203muscomposition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 6: [[Permalink|http://imslp.org/wiki/The_Star-Spangled_Banner_%28Smith,_John_Stafford%29]] Here the names of the compositions and their arrangements match on both the sources. Hence the music compositions are identical.

<br/><br/>
<a name="example7"></a>
<a href="images/Example215composition.jpg" target="_blank">
 <img src="images/Example215composition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 7: [[Permalink|http://www.secondhandsongs.com/performance/38178]] Here the names of the compositions and a few of their recorded versions match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example8"></a>
<a href="images/Example204muscomposition.jpg" target="_blank">
 <img src="images/Example204muscomposition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 8](#wiki-pattern8) Example 8: [[Permalink|http://www.allmusic.com/song/i-can-never-say-goodbye-mt0029022869]] Here the names of the compositions and their recorded albums match on both the sources. Hence the compositions are identical.

<br/><br/>
<a name="example9"></a>
<a href="images/Example221composition.jpg" target="_blank">
 <img src="images/Example221composition.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 9](#wiki-pattern9) Example 9: [[Permalink|http://imslp.org/wiki/Sea_Pictures,_Op.37_%28Elgar,_Edward%29]] Here the names of the compositions, their first performance dates and their places of first performance match on both the sources. Hence the compositions are identical.