## Identity Criterion for Comedian type 


### Features for establishing identity relationships
* ***name_match***: There is a *name_match* if the names of the comedians on both the sources are same or match approximately. Sometimes comedians' names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* ***group_match***: There is a *group_match* if the group listed in Freebase property /comedy/comedian/groups (Comedy groups) matches with the group listed on the other source.

* ***awards_match***: There is an *awards_match* if at least one of the nominations or awards (with country/association, category and year info) received by the comedian listed in Freebase topic match with the awards on the other source.

### General guidelines for establishing identity between two Comedians
Here are some typical patterns for determining identity of two comedians:

1. <a name="pattern1"></a> *name_match* and *group_match*. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *awards_match*. ([Example 2](#wiki-example2))

### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/film/actor|http://www.freebase.com/comedy/comedian]].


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