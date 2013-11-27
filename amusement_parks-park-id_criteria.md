## Identity Criterion for Amusement Park type

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names or aliases of the amusement parks match *exactly* on both the sources.

* ***opened_match***: There is an *opened_match* if the park’s opened date (year is enough) listed in Freebase property /amusement_parks/park/opened (Opened) matches with the opened date on the other source.

* ***closed_match***: There is a *closed_match* if the park’s closed date (year is enough) listed in Freebase property /amusement_parks/park/closed (Closed) matches with the closed date on the other source.

* ***rides_match***: There is a *rides_match* if at least one of the park’s rides listed in Freebase property /amusement_parks/park/rides (Rides) matches with the rides on the other source.

* ***owner_match***: There is an *owner_match* if at least one of the park’s owners listed in Freebase property /amusement_parks/park/owner (Owner) or ([[business/asset/owners|http://www.freebase.com/business/asset/owners]] since it is a [[delegated property|http://wiki.freebase.com/wiki/Property_delegation]] ) matches with the owners on the other source.


### General guidelines for establishing identity between two Amusement Parks
Here are some typical patterns for determining identity of two amusement parks:

1. <a name="pattern46.1"></a> *name_match* and *opened_match* ([Example 1](#wiki-example46.1))

2. <a name="pattern46.2"></a> *name_match* and *closed_match* ([Example 2](#wiki-example46.2))

3. <a name="pattern46.3"></a> *name_match* and *rides_match* ([Example 3](#wiki-example46.3), [Example 4](#wiki-example46.4))

4. <a name="pattern46.4"></a> *name_match* and *owner_match* ([Example 5](#wiki-example46.5))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /amusement_parks/park:
* [[/location/location|http://www.freebase.com/location/location]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/location-location-id_criteria]] .
* [[/travel/tourist_attraction|http://www.freebase.com/travel/tourist_attraction]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/travel-tourist_attraction-id_criteria]].

### Examples

<br/><br/>
<a name="example46.1"/>
<a href="images/Example315park.jpg" target="_blank">
<img src="images/Example315park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern46.1) Example 1: [[Permalink|http://www.japan-guide.com/e/e4021.html]] Here the names of the amusement parks and their opening dates match on both the sources. Hence the parks are identical.

<br/><br/>
<a name="example46.2"/>
<a href="images/Example316park.jpg" target="_blank">
<img src="images/Example316park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern46.2) Example 2: [[Permalink|http://www.roller-coaster.com.au/park.php?pid=4]] Here the names of the amusement parks and their closing dates match on both the sources. Hence the parks are identical.

<br/><br/>
<a name="example46.3"/>
<a href="images/Example317park.jpg" target="_blank">
<img src="images/Example317park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern46.3) Example 3: [[Permalink|http://www.elitchgardens.com/rides/thrill-rides/sidewinder/]] Here the names of the amusement parks and one of the rides match on both the sources. Hence the parks are identical.

<br/><br/>
<a name="example46.4"/>
<a href="images/Example332park.jpg" target="_blank">
<img src="images/Example332park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern46.3) Example 4: [[Permalink|http://www.themeparkreview.com/parks/park.php?pageid=181&box=7]] Here though the rides match, the names of the amusement parks do not match completely. Hence the parks are not identical.


<br/><br/>
<a name="example46.5"/>
<a href="images/Example322park.jpg" target="_blank">
<img src="images/Example322park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern46.4) Example 5: [[Permalink|https://www.carowinds.com/media-center/park-history]] Here the names of the amusement parks and their owners (business/asset/owners property value) match on both the sources. Hence the parks are identical.
