## Table of Contents

1. [Issue](#wiki-issue)
2. [Olympic Athlete](#wiki-olyathlete)
3. [Park](#wiki-park)
4. [US State](#wiki-usstate)


<a name="issue"/>
## ISSUE

**[[/business/issue|http://www.freebase.com/business/issue]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the business issues’ names match on both the sources. Sometimes issue names may include or exclude parts such as “common”, “stock”, “share” etc. For ex: “GE share’ vs “General Electric Co Common Stock”.

* ***issuer_match***: There is an *issuer_match* if the business issuer which issued the issue listed in Freebase property /business/issue/issuer (Issuer) matches on both the sources. 

* ***type_of_issue_match***: There is a *type_of_issue_match* if the business issue type listed in freebase property/issue/type_of_issue(Type of Issue) is same on both the sources.

* ***trading_symbol_match***: There is a *trading_symbol_match* if the business trading symbol listed in Freebase property /business/issue/trading_symbol (Trading symbol) matches with the trading symbol on the other source.

* ***holders_match***: There is a *holders_match* if at least one of the issue holders listed on Freebase property /business/issue/holder (Holders) matches on both the sources.

* ***first_issued_match*** : There is a *first_issued_match* if the date (year is enough) that the issue was first issued on matches with the date on the other source.

* ***cancellation_date_match*** : There is a *cancellation_date_match* if the date (year is enough) that the issue was cancelled on matches with the date on the other source.

### General guidelines for establishing identity between two business issues  
Here are some typical patterns for determining identity of business issues:

1. <a name="pattern35.1"></a> *name_match* and *issuer_match* and *type_of_issue_match*. ([Example 1](#wiki-example35.1))

2. <a name="pattern35.2"></a> *name_match* and *trading_symbol_match* ([Example 2](#wiki-example35.2))

3. <a name="pattern35.3"></a> *name_match* and *holders_match* ([Example 3](#wiki-example35.3))

4. <a name="pattern35.4"></a> *name_match* and *first_issued_match* ([Example 4](#wiki-example35.4))

5. <a name="pattern35.5"></a> *name_match* and *cancellation_date_match* ([Example 5](#wiki-example35.5))


### Examples

<br/><br/>
<a name="example35.1"/>
<a href="images/Example271issue.jpg" target="_blank">
<img src="images/Example271issue.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern35.1) Example 1: [[Permalink|http://ih.advfn.com/p.php?pid=qkquote&symbol=N%5EMGLN]] Here the names of the issues, their stock types and the issuers match on both the sources. Hence the issues are identical.

<br/><br/>
<a name="example35.2"/>
<a href="images/Example272issue.jpg" target="_blank">
<img src="images/Example272issue.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern35.2) Example 2: [[Permalink|http://www.nasdaq.com/symbol/tops]] Here the names of the issues and their trading symbols match on both the sources. Hence the issues are identical.

<br/><br/>
<a name="example35.3"/>
<a href="images/Example273issue.jpg" target="_blank">
<img src="images/Example273issue.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern35.3) Example 1: [[Permalink|http://finance.yahoo.com/q/mh?s=OPTT+Major+Holders]] Here the names of the issues and one of their holders match on both the sources. Hence the issues are identical. 

<br/><br/>
<a name="example35.4"/>
<a href="images/Example313issue.jpg" target="_blank">
<img src="images/Example313issue.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern35.4) Example 4: [[Permalink|http://www.nsandi.com/savings-premium-bonds-history-ernie-and-premium-bonds]] Here the names of the issues and their issued dates match on both the sources. Hence the issues are identical. 

<br/><br/>
<a name="example35.5"/>
<a href="images/Example314issue.jpg" target="_blank">
<img src="images/Example314issue.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 5](#wiki-pattern35.5) Example 5: [[Permalink|http://shares.telegraph.co.uk/quote/?epic=CBRY]] Here the names of the issues and their cancellation dates match on both the sources. Hence the issues are identical. 


<a name="olyathlete">

## OLYMPIC ATHLETE

**[[/olympics/olympic_athlete|http://www.freebase.com/olympics/olympic_athlete]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names or aliases of olympic athletes match on both the sources. Sometimes names may include nicknames, prefix/suffix, or maiden names.

* ***events_competed_in_match***: There is an  *events_competed_in_match* if at least one of the athlete’s olympic competing events listed in Freebase property /olympics/olympic_athlete/medals_won (Events Competed In) matches on both the sources.

* ***demonstration_medals_won_match***: There is a  *demonstrations_medals_won_match* if at least one of the athlete’s demonstration medals won listed in Freebase property /olympics/olympic_athlete/demonstration_medals_won (Demonstration medals won) matches with the demonstration medals on the other source.

* ***demonstration_events_competed_in_match***: There is a *demonstration_events_competed_in_match* if at least one of the demonstration events listed in Freebase property /olympics/olympic_athlete/demonstration_events_competed_in (Demonstration events competed in) matches with the demonstration events on the other source.  


### General guidelines for establishing identity between two Olympic Athletes
Here are some typical patterns for determining identity of olympic athletes:
 
1. <a name="pattern45.2"></a> *name_match* and *events_competed_in_match* ([Example 1](#wiki-example45.1)) 

2. <a name="pattern45.2"></a> *name_match* and *demonstration_medals_won_match* ([Example 2](#wiki-example45.2))

3. <a name="pattern45.3"></a> *name_match* and *demonstration_events_competed_in_match* ([Example 3](#wiki-example45.3))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /olympics/olympic_athlete:
* [[/people/person|http://www.freebas***e.com/people/person]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/people-person-id_criteria]] .
* [[/sports/pro_athlete|http://www.freebase.com/sports/pro_athlete]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/sports-athlete-id_criteria]].


## Examples 

<br/><br/>
<a name="example45.1"/>
<a href="images/Example306olyathlete.jpg" target="_blank">
<img src="images/Example306olyathlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern45.1) Example 1: [[Permalink|http://www.databaseolympics.com/players/playerpage.htm?ilkid=KOCOTBEN01]] Here the names of the olympic athletes and the events they competed in match on both the sources. Hence the olympic athletes are identical.

<br/><br/>
<a name="example45.2"/>
<a href="images/Example308olyathlete.jpg" target="_blank">
<img src="images/Example308olyathlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern45.2) Example 2: [[Permalink|http://www.coach.ca/melissa-soligo-p143135]] Here the names of the olympic athletes and the demonstration medals won match on both the sources. Hence the olympic athletes are identical.

<br/><br/>
<a name="example45.3"/>
<a href="images/Example307olyathlete.jpg" target="_blank">
<img src="images/Example307olyathlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern45.3) Example 3: [[Permalink|http://www.sports-reference.com/olympics/athletes/no/dordi-nordby-1.html]] Here the names of the olympic athletes and one of the demonstration events competed in match on both the sources. Hence the olympic athletes are identical.



<a name="park">

## PARK

**[[/amusement_parks/park|http://www.freebase.com/amusement_parks/park]]**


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


<a name="usstate">

## US State

**[[/location/us_state|http://www.freebase.com/location/us_state]]**

### Features for establishing identity relationships

* ***name_match*** : There is a *name_match* if the names of the US States listed on both the sources match. Sometimes names may match approximately due to abbreviations or empirical names such as NC vs North Carolina or NY for New York.

* ***capital_name_match***: There is a *capital_name_match* if the US state capital listed in Freebase property /location/us_state/capital (Capital) matches with the capital on the other source.

### General guidelines for establishing identity between US States
Here are some typical patterns for determining identity of two US states:

1. <a name="pattern52.1"></a> *name_match* and *capital_name_match* ([Example 1](#wiki-example52.1))

### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /location/us_state:
* [[/location/dated_location|http://www.freebase.com/location/dated_location]] type [[identity criteria|location-dated_location-id_criteria]] .
* [[/location/location|http://www.freebase.com/location/location]] type [[identity criteria|location-location-id_criteria]].
* [[/location/statistical_region|http://www.freebase.com/location/statistical_region]] type [[identity criteria|location-statistical_region-id_criteria]].
* [[/location/administrative_location|http://www.freebase.com/location/administrative_location]] type [[identity criteria|location-administrative_location-id_criteria]].

### Examples

<br/><br/>

<a name="example52.1"/>
<a href="images/Example320usstate.jpg" target="_blank">
<img src="images/Example320usstate.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern52.1) Example 1: [[Permalink|http://www.50states.com/scarolin.htm#.Uj0_M2RdfoA]] Here the names of the US states and their capitals match on both the sources. Hence the US states are identical.