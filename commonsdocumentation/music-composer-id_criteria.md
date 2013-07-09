## Identity Criterion for Composer type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/music/composer|http://www.freebase.com/music/composer]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships

* _**name_match**_:  There is a _name_match_ if the names of the music composers on both the sources are same or an approximate match. Sometimes composer names may have initials, prefix, maiden names, nick names. These should be taken into consideration.
* _**works_composed_match**_ : There is a _works_composed_match_ if at least one of the composer’s composed works listed in Freebase property /music/composer/compositions (Composition)  matches with the composed works on the other source.
* _**awards_match**_ : There is an ''awards_match'' if at least one of the nominations or awards (country/association, category, and year) received by the music composer matches with the nominations or awards on the other source.

### General guidelines for establishing identity between two Music Composers
Here are some typical patterns for determining identity of music composers:

1. <a name="pattern1"></a> _name_match_ and _works_composed_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _awards_match_. ([Example 2](#wiki-example2))


### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/music/composer|http://www.freebase.com/music/composer]].

### Examples

<br/><br/>
<a name="example1"/>
<a href="images/Example168muscomp.jpg" target="_blank">
 <img src="images/Example168muscomp.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.fabermusic.com/Composers-Featured-Works.aspx?ComposerId=376]] Here the names of the composers and one of their composed works match on both the sources. Hence the music composers are identical.

<br/><br/>
<a name="example2"/>
<a href="images/Example167muscomp.jpg" target="_blank">
 <img src="images/Example167muscomp.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.presser.com/Composers/info.cfm?Name=ELLENTAAFFEZWILICH]] Here the names of the composers and one of the awards received by them match on both the sources. Hence the composers are identical.