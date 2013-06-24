## Identity Criterion for Record Producer type
The general information on the Identity Criterion for various freebase types is given at  [[identity criteria for types|https://github.com/freebase-schema/freebase/wiki/Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/music/producer|http://www.freebase.com/music/producer]], please make edits directly to the features and guidelines below.


### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names of the music producers or their aliases on both the sources match. The match may also be approximate due to the topics having person’s maiden names, nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* **_tracks_produced_match_**: There is a _tracks_produced_match_ if at least one of the produced tracks listed under Freebase property /music/producer/tracks_produced (Tracks produced) matches with the tracks listed on the other source.

* **_releases_produced_match_** : There is a _releases_produced_match_ if at least one of the produced releases listed under Freebase property /music/producer/releases_produced (Releases produced) matches with the releases listed on the other source.

* _**awards_match**_: There is an _awards_match_ if at least one of the received nominations or awards (with the association/country, category and years) matches with the awards on the other source.


### General guidelines for establishing identity between two Record Producers
Here are some typical patterns for determining identity of record producers:

1.  <a name="pattern1"></a> _name_match_ and _releases_produced_match_. ([Example 1](#wiki-example1))
1.  <a name="pattern2"></a> _name_match_ and _tracks_produced_match_. ([Example 2](#wiki-example2))
1.  <a name="pattern3"></a> _name_match_ and _awards_match_. ([Example 3](#wiki-example3))


### Additional patterns and features
If the music producer is a person, then the [[identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/music/producer|http://www.freebase.com/music/producer]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example195musicprod.jpg" target="_blank">
 <img src="images/Example195musicprod.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.allmusic.com/artist/jon-landau-mn0000255986]] Here the names of the music producers and several of their releases produced match on both the sources. Hence the music producers are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example196musicprod.jpg" target="_blank">
 <img src="images/Example196musicprod.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.discogs.com/artist/Iain+O%27Higgins]] Here the names of the music producers and some of their produced tracks match on both the sources. Hence the music producers are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example197musicprod.jpg" target="_blank">
 <img src="images/Example197musicprod.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.imdb.com/name/nm0419889/]] Here the names of the music producers and one of their awards match on both the sources. Hence the music producers are identical.