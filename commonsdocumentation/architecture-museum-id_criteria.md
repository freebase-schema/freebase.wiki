## Identity Criterion for Museum type
The general information on the Identity Criterion for various freebase types is given at  [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/architecture/museum|http://www.freebase.com/architecture/museum]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_ if the names of the museum or their aliases on both the sources are same or close match.

* **_established_match_**: There is an _established_match_ if the museum established/opened date (year is enough) listed in Freebase property /architecture/museum/established (Established) matches with the established date on the other source.

* _**address_match**_: There is an _address_match_ if the museum address (city, state, country) listed in Freebase property /architecture/museum/address (Address) matches with the address on the other source.

* _**director_match**_: There is a _director_match_ if the museum governing body’s lead person/director listed in Freebase property /architecture/museum/director (Director) matches with the lead person/director on the other source.


### General guidelines for establishing identity between two Museums
Here are some typical patterns for determining identity of two museums:

1. <a name="pattern1"></a> _name_match_ and _established_match_
([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _address_match_
([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and _director_match_
([Example 3](#wiki-example3))

### Additional Patterns and Features
[[Identity features, patterns and examples|travel-tourist_attraction-id_criteria]] for [[/travel/tourist_attraction|http://www.freebase.com/travel/tourist_attraction]] type are also applicable for establishing identity relationships in type [[/architecture/museum|http://www.freebase.com/architecture/museum]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example212museum.jpg" target="_blank">
 <img src="images/Example212museum.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://whitney.org/About/History]] Here the names of the museums and the years of their establishment are same on both the sources. Hence the museums are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example213museum.jpg" target="_blank">
 <img src="images/Example213museum.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.amnh.org/]] Here the names of the museums and their addresses match on both the sources. Hence the museums are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example214museum.jpg" target="_blank">
 <img src="images/Example214museum.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.guggenheim.org/bilbao]] Here the names of the museums and their directors match on both the sources. Hence the museums are identical.