## Identity Criterion for Building type


### Features for establishing identity relationships
* ***name_match***: There is a *name_match* if the names of the buildings or their aliases listed on both the sources match. Sometimes building names may match approximately, may be localized or may be abbreviated.

* ***occupant_match***: There is an *occupant_match* if at least one of the occupants listed in Freebase property /architecture/building/occupant (Occupant) matches with the occupants on the other source.

* ***building_complex_match***: There is a *building_complex_match* if the larger building complex listed in Freebase property /architecture/building/building_complex (Building Complex) matches with the building complex on the other source.


### General guidelines for establishing identity between two Buildings
Here are some typical patterns for determining identity of two buildings:

1. <a name="pattern1"></a> *name_match* and *occupant_match*. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *building_complex_match*. ([Example 2](#wiki-example2))



### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type [[/architecture/building|http://www.freebase.com/architecture/building]]:
* [[/architecture/structure|http://www.freebase.com/architecture/structure]] type [[identity criteria|architecture-structure-id_criteria]] .
* [[/location/location|http://www.freebase.com/location/location]] type [[identity criteria|location-location-id_criteria]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example190building.jpg" target="_blank">
 <img src="images/Example190building.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://rom.on.ca/about/crystal/index.php]] Here the names of the buildings and their occupants match on both the sources. Hence the buildings are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example189building.jpg" target="_blank">
 <img src="images/Example189building.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.experiencela.com/destinations/859]] Here the names of the buildings and their building complexes match on both the sources. Hence the buildings are identical.