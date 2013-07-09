## Identity Criterion for location type 
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/location/location|https://www.freebase.com/location/location]], please make edits directly to the features and guidelines below:

### Features for establishing identity relationships

* **_name_match_**: There is a _name_match_ if the name of the locations or their aliases listed on both the sources match. Sometimes location names may match approximately, may be localized or may be abbreviated on the sources (For ex. SC vs South Carolina or SoCal vs Southern California) . 
* **_geographic_region_compatibility_**: The locations listed on both the sources have _geographic_region_compatibility_ if the semantic types for external topic and freebase topic match with values in column 1 and column 2 in one of the rows in the table below, and the compatibility column has a YES in the same row.

| External Source Type | Freebase Semantic Type | Compatibility |
| ------------- |:-------------:|:-----:|
| sublocality (smaller than a city) | /location/neighborhood| YES |
| city, town, village or township | /location/neighborhood | YES |
| city, town, village or township | /location/citytown | YES |
| county | /location/citytown | NO (but there are exceptions of compatibility, eg., /en/san_francisco is both a city and a county) |
| county | /location/neighborhood | NO |
| county | /location/administrative_division | YES |
| state, region, or province | /location/citytown | NOT compatible in US, but compatible in many other countries (eg. Berlin, Shanghai) |
| state, region, or province | /location/neighborhood | NO |
| state, region, or province | /location/administrative_division | YES |

* **_geolocation_match_**: There is a _geolocation_match_ if the latitudes and longitudes from property /location/location/geolocation match with the latitudes and longitudes of the location on the other source. In particular if the difference in distance emanating from different geocodes (computed [[here|http://www.movable-type.co.uk/scripts/latlong.html]]) is around 5% or less of the area of the entity being compared, then it is a geolocation_match. (The reason that the area of the entity is used to compare with the distance difference is that entity areas are readily available while lengths and widths of entities are difficult to find in information sources)

* _**contains_match**_: There is a _contains_match_ if the Freebase location contains a smaller location listed in Freebase property /location/location/contains, and it matches with the smaller location that the location on the other source contains.

* _**contained_by_match**_: There is a _contained_by_match_ if the Freebase location is contained by a bigger location listed in Freebase property /location/location/containedby, and it matches with the bigger location that the other source location is contained by. The contained_by location should be at fine-grained enough level so as to be discriminating, for example not as large as Earth or Northern Hemisphere.

* _**USBG_name_match**_: USBG is a name given to a location by the United States Board on Geographic Names. There is a _USBG_name_match_ if the USBG name in Freebase property /location/location/usbg_name matches with the USBG name on the other source.

* _**GNIS_ID_match**_: GNIS is an ID for features cataloged by the United States Geographic Names Information System. There is a _GNIS_ID_match_ if the GNIS ID for the location listed in Freebase property /location/location/gnis_feature_id is same on both the sources.

* _**GEOnet_Feature_ID_match**_: GEOnet Feature ID is a unique Feature ID used by GeoNet for features outside of the United States. There is a _GEOnet_Feature_ID_match_ if the GEOnet Feature ID listed in Freebase property /location/location/gns_ufi matches with the GEOnet Feature ID on the other source.

* _**street_address_match**_: There is a _street_address_match_ if the complete address of the location (including street name, city, state, and country) listed in Freebase property /location/location/street_address matches with the street address on the other source.

* _**events_match**_: There is an _events_match_ between the sources if one or more events that happened at this location listed in Freebase property /location/location/events match with the events on the other source. Events should be distinctive enough such as famous conferences/treaties, wars/battles, natural calamities, big sports competitions, awards ceremonies.

* _**people_born_here_match**_: There is a _people_born_here_match_ between the sources if one or more famous people born in this location listed in the Freebase topic blurb match in both the sources.


### General guidelines for establishing identity between two locations 
As a general rule of thumb, locations should not be merged if one of the topics is about an abstract entity such as a business_operation, /business/organization, /education/university, while the other topic references the location of the entity ([Example 9](#wiki-example9),[Example 10](#wiki-example10),[Example 11](#wiki-example11)). 

Here are some typical patterns for determining identity of two locations:

1.  <a name="pattern1"></a> _name_match_ and  _geographic_region_compatibility_ and _geolocation_match_  ([Example 1](#wiki-example1), [Example 2](#wiki-example2)). ([Example 8](#wiki-example8) for counterexample)
1.  <a name="pattern2"></a> _name_match_ and _geographic_region_compatibility_ and _contains_match_ ([Example 3](#wiki-example3))
1.  <a name="pattern3"></a> _name_match_ and _geographic_region_compatibility_ and _contained_by_match_ ([Example 4](#wiki-example4))
1.  <a name="pattern4"></a> _name_match_ and _street_address_match_ ([Example 5](#wiki-example5))
1.  <a name="pattern5"></a> _name_match_ and _geographic_region_compatibility_ and _events_match_ ([Example 6](#wiki-example6))
1.  <a name="pattern6"></a> _name_match_ and _USBG_name_match_ 
1.  <a name="pattern7"></a> _GNIS_ID_match_
1.  <a name="pattern8"></a> _GEOnet_Feature_ID_match_ 
1.  <a name="pattern9"></a> _name_match_ and _people_born_here_match_ ([Example 7](#wiki-example7))

<br/><br/>

### Examples 

<a name="example1"/>
<a href="images/Example1.png" target="_blank">
 <img src="images/Example1.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: Here the difference in geocodes is equivalent to 2.328 km which is very small compared to a 600.6 km<sup>2</sup> area of [[SanFrancisco|http://en.wikipedia.org/wiki/San_Francisco]]) and less than 5% of the size of San Francisco area. Hence it is a match. 

<br/><br/>
<a name="example2"/>
<a href="images/Example2.png" target="_blank">
 <img src="images/Example2.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 2: Here the same geocodes as in Example 1 are used for Tenderloin and Telegraph Hill, which are neighborhoods in San Francisco. But the difference in geocodes equivalent to 2.328 km, is much larger (more than 100%) than the neighborhood size of 0.56 km<sup>2</sup> for [[TelegraphHill|http://en.wikipedia.org/wiki/Telegraph_Hill,_San_Francisco]]). Hence it is not a match since we are comparing the neighborhoods.

<br/><br/>
<a name="example3"/>
<a href="images/Example65.jpg" target="_blank">
 <img src="images/Example65.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 3: [[Permalink|http://en.wikipedia.org/wiki/Valley_of_the_Kings]] Here the names of both the locations match and both of them contain KV5. Hence it is a match.

<br/><br/>
<a name="example4"/>
<a href="images/Example66.jpg" target="_blank">
 <img src="images/Example66.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 4: [[Permalink|http://www.millcitymuseum.org/building-history]] In this example, the name of the location on Left Hand Side (LHS) matches with the Alias name on the Right Hand Side (RHS). Also the value of the contained_by property matches on both the sources. Hence it is a match.

<br/><br/>
<a name="example5"/>
<a href="images/Example68.jpg" target="_blank">
 <img src="images/Example68.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 5: [[Permalink|http://www.bl.uk/]] Here the name of the location and their complete street addresses (including street name, city, country) match on both the sources. Hence it is a match.

<br/><br/>
<a name="example6"/>
<a href="images/Example67.jpg" target="_blank">
 <img src="images/Example67.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 6: [[Permalink|http://en.wikipedia.org/wiki/Pitcairn]] Here the names of the locations match and an event that occurred at this location also matches between the sources. Hence it is a match.

<br/><br/>
<a name="example7"/>
<a href="images/Example78.jpg" target="_blank">
 <img src="images/Example78.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 9](#wiki-pattern9) Example 7: Here the locations listed on both sides have a name match and are also listed as the birthplace of Yuri Gagarin (First Soviet Astronaut). Hence it is a match.

<br/><br/>
<a name="example8"/>
<a href="images/Example143location.jpg" target="_blank">
 <img src="images/Example143location.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 8: These topics have approximately matching names and geolocation match (an acceptable geocode difference equivalent to 3.813km computed [[here|http://www.movable-type.co.uk/scripts/latlong.html]]) ), but due to their geographic region incompatibility (province vs /location/citytown), it is not a match.

<br/><br/>
<a name="example9"/>
<a href="images/Example5.png" target="_blank">
 <img src="images/Example5.png" border="1" height="400" width="625">
</a>

<br/><br/>
Example 9: Queensland Museum South Bank on LHS is a specific location of the Queensland Museum, which is an entity. Hence these two topics are not a match.

<a name="example10 "/>
<a href="images/Example6.png" target="_blank">
 <img src="images/Example6.png" border="1" height="400" width="625">
</a>

<br/><br/>
Example 10: The RHS source has Ars Electronica organization which is an arts and technology museum organization, while LHS has Ars Electronica Center which is one of the museum center location for the organization. Hence these two topics are not a match.

<a name="example11"/>
<a href="images/Example7.jpg" target="_blank">
 <img src="images/Example7.jpg" border="1" height="400" width="625">
</a>

Example 11: Stanford University  is an educational institution entity while Stanford University, main campus is the grounds or property on which the Stanford University is located. Hence these two topics are not a match.
