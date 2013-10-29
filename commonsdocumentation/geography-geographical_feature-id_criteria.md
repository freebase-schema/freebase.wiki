## Identity Criterion for Geographical Feature type

### Features for establishing identity relationships
* ***name_match***: There is a *name_match* if the names of the geographical features or their aliases on both the sources are same.

* ***category_match***: There is a *category_match* if at least one of the geographical feature categories listed in Freebase property /geography/geographical_feature/category (Category) matches with the categories listed on the other source.


### General guidelines for establishing identity between two Geographical Features
Here are some typical patterns for determining identity of geographical features:

1. <a name="pattern1"></a> *name_match* and *category_match*
([Example 1](#wiki-example1))

### Additional Patterns and Features
[[Identity features, patterns and examples|location-location-id_criteria]] for [[/location/location/|http://www.freebase.com/location/location]] type are also applicable for establishing identity relationships in type [[/geography/geographical_feature|http://www.freebase.com/geography/geographical_feature]].


### Examples

<br/><br/>
<a name="example1"/>
<a href="images/Example210geofeature.jpg" target="_blank">
 <img src="images/Example210geofeature.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.turkeytravelplanner.com/go/Istanbul/Sights/Bosphorus]] Here the names of the geographical features and their categories match on both the sources. Hence the geographical features are identical.