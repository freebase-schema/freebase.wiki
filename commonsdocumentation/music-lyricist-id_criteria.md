## Identity Criterion for Music Lyricist type


### Features for establishing identity relationships
* ***name_match*** : There is a *name_match* if the names or aliases of the lyricists on both the sources match. The match may also be approximate due to the topics having person’s maiden names, nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* ***lyrics_written_match***: There is a *lyrics_written_match* if at least one of the lyrics written for the composition listed in the Freebase property /music/lyricist/lyrics_written (Lyrics Written) matches with the composition on the other source.

* ***awards_match*** : There is an *awards_match* if at least one of the nominations or awards (country/association, category and year) received by the lyricist matches with the nominations or awards on the other source.


### General guidelines for establishing identity between two Lyricists  
Here are some typical patterns for determining identity of two lyricists:

1. <a name="pattern1"></a> *name_match* and *lyrics_written_match*
([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *awards_match*
([Example 2](#wiki-example2))


### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/music/lyricist|http://www.freebase.com/music/lyricist]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example207lyricist.jpg" target="_blank">
 <img src="images/Example207lyricist.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.discogs.com/artist/Michael+Julien]] Here the names of the lyricists and one of their written lyrics match on both the sources. Hence the music lyricists are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example208lyricist.jpg" target="_blank">
 <img src="images/Example208lyricist.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.gradesaver.com/author/bertolt-brecht/]] Here the names of the lyricists and one awards received by them match on both the sources. Hence the lyricists are identical.