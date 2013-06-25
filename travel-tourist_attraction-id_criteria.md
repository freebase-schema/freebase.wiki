## Identity Criterion for Tourist Attraction type
The general information on the Identity Criterion for various freebase types is given at  [[identity criteria for types|https://github.com/freebase-schema/freebase/wiki/Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/travel/tourist_attraction|http://www.freebase.com/travel/tourist/attraction]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships 
* _**name_match**_: There is a _name_match_ if the names of the tourist attractions or their aliases listed on both the sources match. Sometimes tourist attraction names may match approximately, may be localized or may be abbreviated on the sources.

* _**near_travel_destination_match**_: There is a _near_travel_destination_match_ if at least one of the locations that the attraction is located in or nearby listed under the Freebase property /travel/tourist_attraction/near_travel_destination (Near Travel Destination) matches with the locations on the other source.


### General guidelines for establishing identity between two Tourist Attractions
Here are some typical patterns for determining identity of tourist attractions:

1. <a name="pattern1"></a> _name_match_ and _near_travel_destination_match_
([Example 1](#wiki-example1) )



### Additional Patterns and Features
[[Identity features, patterns and examples|location-location-id_criteria]] for [[/location/location/|http://www.freebase.com/location/location]] type are also applicable for establishing identity relationships in type [[/travel/tourist_attraction|http://www.freebase.com/travel/tourist_attraction]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example209tourattraction.jpg" target="_blank">
 <img src="images/Example209tourattraction.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.visitsierraleone.org/attractions/nature-and-wildlife/Yawri-Bay.html]] Here the names of the tourist attractions and their near travel destinations match on both the sources. Hence the tourist attractions are identical.