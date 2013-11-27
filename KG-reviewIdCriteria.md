## Table of Contents

1. [Issue](#wiki-issue)
2. [Olympic Athlete](#wiki-olyathlete)
3. [US State](#wiki-usstate)
4. [Animal Breed](#wiki-animalbreed)
5. [Musical Group](#wiki-musgroup)
6. [Theater Actor](#wiki-theateractor)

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

<a name="animalbreed">

## Animal Breed

**[[/biology/animal_breed|http://www.freebase.com/biology/animal_breed]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the breed on both the sources are same or match approximately. 

* ***breed_of_match***: There is a *breed_of_match* if the animal listed in Freebase property /biology/animal_breed/breed_of (Breed of) matches with the animal on the other source.

* ***registered_with_match***: There is a *registered_with_match* if the registry that the animal breed registered with listed in Freebase property /biology/animal_breed/registered_with (Registered with) matches with the registry on the other source.

* ***place_of_origin_match***: There is a *place_of_origin_match* if the breed’s place of origin listed in Freebase property /biology/animal_breed/place_of_origin (Place of origin) matches with the place of origin on the other source.

* ***breed_examples_match***: There is a *breed_examples_match* if at least one of the breed example animals listed in Freebase property /biology/animal_breed/examples (Examples) matches with the example animals on the other source.


### General guidelines for establishing identity between two Animal Breeds
Here are some typical patterns for determining identity of two animal breeds:

1. <a name="pattern47.1"></a> *name_match* and *breed_of_match* 
([Example 1](#wiki-example47.1))

2. <a name="pattern47.2"></a> *name_match* and *registered_with_match* ([Example 2](#wiki-example47.2))

3. <a name="pattern47.3"></a> *name_match* and *place_of_origin_match* 
([Example 3](#wiki-example47.3))

4. <a name="pattern47.4"></a> *name_match* and *breed_examples_match* 
([Example 4](#wiki-example47.4))


### Examples

<br/><br/>

<a name="example47.1"/>
<a href="images/Example318breed.jpg" target="_blank">
<img src="images/Example318breed.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 1](#wiki-pattern47.1)  Example 1: [[Permalink|http://www.equiworld.com/ssa/andalusian/]] Here the names of the breeds and the animals they are breed of match on both the sources. Hence it is a match.

<br/><br/>

<a name="example47.2"/>
<a href="images/Example319breed.jpg" target="_blank">
<img src="images/Example319breed.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 2](#wiki-pattern47.2)  Example 2: [[Permalink|http://www.akc.org/breeds/grand_basset_griffon_vendeen/index.cfm]] Here the names of the animal breeds and the registry they are registered with match on both the sources. Hence it is a match.

<br/><br/>

<a name="example47.3"/>
<a href="images/Example321breed.jpg" target="_blank">
<img src="images/Example321breed.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 3](#wiki-pattern47.3)  Example 3: [[Permalink|http://www.scarletmacawpetshop.com/index.php?option=com_content&view=article&id=36:brazilian-terrier&catid=1:dogs-profiles&Itemid=8]] Here the names of the animal breeds and their countries of origin match on both the sources. Hence it is a match.

<a name="example47.4"/>
<a href="images/Example324breed.jpg" target="_blank">
<img src="images/Example324breed.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 4](#wiki-pattern47.4)  Example 4: [[Permalink|http://www.petinsurance.com/healthzone/pet-articles/pet-breeds/Portuguese-Water-Dogs.aspx]] Here the names of the animal breeds and few of the example animals match on both the sources. Hence it is a match.

<a name="musgroup">

## Musical Group

**[[/music/musical_group|http://www.freebase.com/music/musical_group]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match*  if the names of the musical groups are same or match closely on both the sources.

* ***membersof_musical_group_match***: There is a *membersof_musical_group_match* if at least one of the group members of the group listed in Freebase property /music/musical_group/member (Members of Musical Group) matches on both the sources.


### General guidelines for establishing identity between two Musical Groups
Here are some typical patterns for determining identity of two musical groups:

1. <a name="pattern32.1"></a> *name_match* and *membersof_musical_group_match* ([Example 1](#wiki-example32.1) )

### Additional Patterns and Features
[[Identity features, patterns and examples|music-artist-id_criteria]] for [[/music/artist/|http://www.freebase.com/music/artist]] type are also applicable for establishing identity relationships in type [[/music/musical_group|http:///www.freebase.com/music/musical_group]].

### Examples

<br/><br/>
<a name="example32.1"></a>
<a href="images/Example323musicalgroup.jpg" target="_blank">
 <img src="images/Example323musicalgroup.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern32.1) Example 1: [[Permalink|http://musicbrainz.org/artist/2f6d511c-0bcd-4926-b363-a98848f63edd/]] Here the names of the musical groups and several of their members match on both the sources. Hence the musical groups are identical.

<a name="theateractor">

## Theater Actor

**[[/theater/theater_actor|http://www.freebase.com/theater/theater_actor]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the actors on both the sources are same or match approximately. Sometimes actor names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* ***theater_roles_match***: There is a  *theater_roles_match* if at least one of the actor’s theater roles (role, play or both from the CVT) listed in Freebase property /theater/theater_actor/theater_roles matches with the theater roles on the other source.

### General guidelines for establishing identity between two Theater Actors
Here are some typical patterns for determining identity of two theater actors:

1. <a name="pattern48.1"></a> *name_match* and *theater_roles_match* . ([Example 1](#wiki-example48.1))

### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/theater/theater_actor|http://www.freebase.com/theater/theater_actor]].

### Examples

<br/><br/>
<a name="example48.1"></a>
<a href="images/Example331theateractor.jpg" target="_blank">
 <img src="images/Example331theateractor.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern48.1) Example 1: [[Permalink|http://www.broadwayworld.com/people/Robert-Morse/]] Here the names of the theater actors and several of their theater roles match. Hence the theater actors are identical.     