## Identity Criterion for Film Actor type 
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/film/actor|http://www.freebase.com/film/actor]], please make edits directly to the features and guidelines below.


### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_ if the names of the actors on both the sources are same or match approximately. Sometimes actors' names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* **_performance_match_**: There is a _performance_match_ if at least one of the actor’s film performances listed in Freebase property /film/actor/film (Film performances) matches with the film performances on the other source.

* _**dubbing_performance_match**_: There is a _dubbing_performance_match_ if at least one of the actor’s dubbing performances listed in Freebase property /film/actor/dubbing_performances (Film dubbing performances) matches with the dubbing performances on the other source.

* _**awards_match**_: There is an _awards_match_ if at least one of the nominations or awards (with country/association, category and year info) received by the actor listed in Freebase topic match with the awards on the other source.

### General guidelines for establishing identity between two Film Actors
Here are some typical patterns for determining identity of two film actors:

1. <a name="pattern1"></a> _name_match_ and _performance_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _dubbing_performance_match_. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and _awards_match_. ([Example 3](#wiki-example3))

### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/film/actor|http://www.freebase.com/film/actor]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example141filmactor.jpg" target="_blank">
 <img src="images/Example141filmactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.imdb.com/name/nm1030819/]] Here the names of the actors in the topic titles do not match but are matched using the aliases. Also some of the film performances done by the actor match on both the sources. Hence the film actors are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example142filmactor.jpg" target="_blank">
 <img src="images/Example142filmactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.imdb.com/name/nm0001691/]] Here the names of the actors and one of their dubbing performances match on both the sources. Hence the film actors are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example170filmactor.jpg" target="_blank">
 <img src="images/Example170filmactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.imdb.com/name/nm0286579/awards]] Here the names of the actors and several awards and nominations received by them match on both the sources. Hence the film actors are identical.