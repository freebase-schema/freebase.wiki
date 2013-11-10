## Table of Contents

2. [Issue](#wiki-issue)
7. [Olympic Athlete](#wiki-olyathlete)
6. [Organization](#wiki-organization)

10. [Park](#wiki-park)
11. [US State](#wiki-usstate)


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




<a name="organization">
## ORGANIZATION

**[[/organization/organization|http://www.freebase.com/organization/organization]]**

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the organizations listed on both the sources are same or match approximately. Sometimes the names may be abbreviated. For ex. EU vs European Union or UN vs United Nations.

* ***headquarters_match***: There is a *headquarters_match* if the organization headquarters address (including city, state, and country) listed in Freebase property /organization/organization/headquarters (Headquarters) matches with the headquarters address on the other source.

* ***date_founded_match***: There is a *date_founded_match* if the organization founding date listed in Freebase property /organization/organization/date_founded (Date founded) matches with the date on the other source.

* ***place_founded_match***: There is a *place_founded_match* if the organization founded place listed in Freebase property /organization/organization/place_founded (Place founded) matches with the place on the other source.

* ***founders_match***: There is a *founders_match* if at least one of the organization founders listed in Freebase property /organization/organization/founder (Founder) matches with the founders on the other source.

* ***board_members_match***: There is a *board_members_match* if at least one of the organization board members listed in Freebase property /organization/organization/board_members (Board members) matches with the board members on the other source.

* ***involved_in_merger_match***: There is an *involved_in_merger_match* if the organization  merger information listed in Freebase property /organization/organization/involved_in_merger  (Involved in merger) matches with the merger information on the other source.

* ***product_of_merger_match***: There is a *product_of_merger_match* if the organization has been created from a merger of organizations and merger information listed in Freebase property /organization/organization/product_of_merger (Product of merger) matches with the merger information on the other source.

* ***email_match***: There is an *email_match* if at least one of the organization emails listed in Freebase property /organization/organization/email (Email) matches with the emails on the other source.

* ***phone no_match***: There is a *phone_no_match* if at least one of the organization phone numbers listed in Freebase property /organization/organization/phone_number (Phone number) matches with the phone number on the other source.

* ***spun_off_from_match***: There is a *spun_off_from_match* if the organization has spun off from another organization and spun off information listed under Freebase property /organization/organization/spun_off_from (Spun Off from) matches with the information on the other source.

* ***spin_off_match***: There is a *spin_off_match* if at least one of the organizations that has spun off listed in Freebase property /organization/organization/spin_off (Spin Off) matches with the spun off organization on the other source.

* ***parent_match***: There is a *parent_match* if the parent organization listed in Freebase property /organization/organization/parent (Parent) matches with the parent organization on the other source.

* ***child_match***: There is a *child_match* if the child organization listed in Freebase property /organization/organization/child (Child) matches with the child organization on the other source.

* ***previous_names_match***: There is a  *previous_names_match* if at least one of the organization’s previous names listed in Freebase property /organization/organization/previous_names (Previous names) matches with the previous names on the other source.

* ***locations_match***: There is a  *locations_match* if at least one of the organization locations such as offices, stores, outlets, plants, campuses listed in Freebase property /organization/organization/organization_locations (Organization_location) matches with the organization locations on the other source.

* ***acquired_by_match***: There is an *acquired_by_match* if the organization has been acquired by another organization and the acquiring organization listed in Freebase property /organization/organization/acquired_by (Acquired_By) matches with the acquiring organization on the other source.

* ***organizations_acquired_match***: There is an *organizations_acquired_match* if at least one of the acquired organizations listed in Freebase property /organization/organization/companies_acuired (Organizations acquired) matches with the acquired organizations on the other source.

* ***leadership_match***: There is a  *leadership_match* if at least one of the organization leaders listed in Freebase property /organization/organization/leadership (Leadership) matches with the leaders on the other source.

* ***partnership_match***: There is a *partnership_match* if at least one of the organization partners listed in Freebase property /organization/organization/partnerships (Partnerships) match with the partners on the other source. 

* ***slogan_match***: There is a *slogan_match* if at least one of the company slogans listed in Freebase property /organization/organization/slogan (Slogan) match with the slogans on the other source.


### General guidelines for establishing identity between two Organizations  
Here are some typical patterns for determining identity of two Organizations:

1. <a name="pattern39.1"></a> *name_match* and *headquarters_match* . ([Example 1](#wiki-example39.1))
  
2. <a name="pattern39.2"></a> *name_match* and *date_founded_match* . ([Example 2](#wiki-example39.2))

3. <a name="pattern39.3"></a> *name_match* and *place_founded_match* . ([Example 3](#wiki-example39.3))

4. <a name="pattern39.4"></a> *name_match_ and _founders_match* . ([Example 4](#wiki-example39.4))

5. <a name="pattern39.5"></a> *name_match* and *board_members_match* . ([Example 5](#wiki-example39.5))  

6. <a name="pattern39.6"></a> *name_match* and *involved_in_merger_match* . ([Example 6](#wiki-example39.6))

7. <a name="pattern39.7"></a> *name_match* and *product_of_merger_match* . 
([Example 7](#wiki-example39.7))

8. <a name="pattern39.8"></a> *name_match* and *email_match* . ([Example 8](#wiki-example39.8)) 
 
9. <a name="pattern39.9"></a> *name_match* and *phone_no_match* . ([Example 9](#wiki-example39.9))

10. <a name="pattern39.10"></a> *name_match* and *spun_off_from_match* . ([Example 10](#wiki-example39.10))

11. <a name="pattern39.11"></a> *name_match* and *spin_off_match* . ([Example 11](#wiki-example39.11))

12. <a name="pattern39.12"></a> *name_match* and *parent_match* . ([Example 12](#wiki-example39.12))

13. <a name="pattern39.13"></a> *name_match* and *child_match* . ([Example 13](#wiki-example39.13))

14. <a name="pattern39.14"></a> *name_match* and *previous_names_match* . ([Example 14](#wiki-example39.14))

15. <a name="pattern39.15"></a> *name_match* and *locations_match* . ([Example 15](#wiki-example39.15))

16. <a name="pattern39.16"></a> *name_match* and *acquired_by_match* . ([Example 16](#wiki-example39.16))

17. <a name="pattern39.17"></a> *name_match* and *acquired_match* . ([Example 17](#wiki-example39.17))

18. <a name="pattern39.18"></a> *name_match* and *leadership_match* . ([Example 18](#wiki-example39.18))

19. <a name="pattern39.19"></a> *name_match* and *partnership_match* . ([Example 19](#wiki-example39.19))

20. <a name="pattern39.20"></a> *name_match* and *slogan_match* . ([Example 20](#wiki-example39.20))


### Examples

<br/><br/>
<a name="example39.1"/>
<a href="images/Example287organization.jpg" target="_blank">
<img src="images/Example287organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern39.1) Example 1: [[Permalink|http://www.fairfieldlocal.org/school_home.aspx?schoolid=1]] Here the names of the organizations and their headquarters match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.2"/>
<a href="images/Example292organization.jpg" target="_blank">
<img src="images/Example292organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern39.2) Example 2: [[Permalink|http://www.redbox.com/timeline]] Here the names of the organizations and their founding years match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.3"/>
<a href="images/Example293organization.jpg" target="_blank">
<img src="images/Example293organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern39.3) Example 3: [[Permalink|http://www.playwrightshorizons.org/about/mission-and-history/]] Here the names of the organizations and the places they were founded match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.4"/>
<a href="images/Example289organization.jpg" target="_blank">
<img src="images/Example289organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern39.4) Example 4: [[Permalink|http://www.crunchbase.com/company/digg]] Here the names of the organizations and one of their founders match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.5"/>
<a href="images/Example288organization.jpg" target="_blank">
<img src="images/Example288organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 5](#wiki-pattern39.5) Example 5: [[Permalink|http://www.reuters.com/finance/stocks/companyOfficers?symbol=DFS]] Here the names of the organizations and several of their board members match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.6"/>
<a href="images/Example312organization.jpg" target="_blank">
<img src="images/Example312organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 6](#wiki-pattern39.6) Example 6: [[Permalink|http://tviv.org/Discovery_Health]] Here the names of the organizations and the new organizations after the merge match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.7"/>
<a href="images/Example303organization.jpg" target="_blank">
<img src="images/Example303organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 7](#wiki-pattern39.7) Example 7: [[Permalink|http://www.vikingline.com/en/Investors-and-the-Group/History/Viking-Line/]] Here the names of the organizations and the organizations that were merged match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.8"/>
<a href="images/Example285organization.jpg" target="_blank">
<img src="images/Example285organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 8](#wiki-pattern39.8) Example 8: [[Permalink|http://www.forth.gr/index_main.php?c=13&l=e]] Here the names of the organizations and one of their emails match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.9"/>
<a href="images/Example286organization.jpg" target="_blank">
<img src="images/Example286organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 9](#wiki-pattern39.9) Example 9: [[Permalink|http://www.fairmont.com/seattle/]] Here the names of the organizations and their phone numbers match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.10"/>
<a href="images/Example297organization.jpg" target="_blank">
<img src="images/Example297organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 10](#wiki-pattern39.10) Example 10: [[Permalink|http://biz.yahoo.com/ic/106/106184.html]] Here the names of the organizations and the organizations they have spun off from match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.11"/>
<a href="images/Example296organization.jpg" target="_blank">
<img src="images/Example296organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 11](#wiki-pattern39.11) Example 11: [[Permalink|http://www.imec.be/ScientificReport/SR2009/HTML/1213529.html]] Here the names of the organizations and one of their spin-offs match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.12"/>
<a href="images/Example301organization.jpg" target="_blank">
<img src="images/Example301organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 12](#wiki-pattern39.12) Example 12: [[Permalink|http://www.insideview.com/directory/fujitsu-ten-limited]] Here the names of the organizations and their parent companies match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.13"/>
<a href="images/Example300organization.jpg" target="_blank">
<img src="images/Example300organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 13](#wiki-pattern39.13) Example 13: [[Permalink|http://www.wesfarmers.com.au/about-us/company-structure.html]] Here the names of the organizations and several of their children organizations match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.14"/>
<a href="images/Example290organization.jpg" target="_blank">
<img src="images/Example290organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 14](#wiki-pattern39.14) Example 14: [[Permalink|http://about.umhb.edu/our-history]] Here the names of the organizations and few of their previous names match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.15"/>
<a href="images/Example291organization.jpg" target="_blank">
<img src="images/Example291organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 15](#wiki-pattern39.15) Example 15: [[Permalink|http://www.houseofblues.com/venues/]] Here the names of the organizations and few of their venues match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.16"/>
<a href="images/Example304organization.jpg" target="_blank">
<img src="images/Example304organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 16](#wiki-pattern39.16) Example 16: [[Permalink|http://www.randomhouse.com/]] Here the names of the organizations and the organizations they were acquired by match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.17"/>
<a href="images/Example305organization.jpg" target="_blank">
<img src="images/Example305organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 17](#wiki-pattern39.17) Example 17: [[Permalink|http://www.radio-one.com/about-us/]] Here the names of the organizations and the organizations they acquired match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.18"/>
<a href="images/Example294organization.jpg" target="_blank">
<img src="images/Example294organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 18](#wiki-pattern39.18) Example 18: [[Permalink|http://www.insideview.com/directory/hamilton-beach-brands-inc]] Here the names of the organizations and one of their leaders match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.19"/>
<a href="images/Example298organization.jpg" target="_blank">
<img src="images/Example298organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 19](#wiki-pattern39.19) Example 19: [[Permalink|http://www.crownpartners.com/about]] Here the names of the organizations and some of their partners match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.20"/>
<a href="images/Example299organization.jpg" target="_blank">
<img src="images/Example299organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 20](#wiki-pattern39.20) Example 20: [[Permalink|http://www.commonground.org/]] Here the names of the organizations and their slogans match on both the sources. Hence the organizations are identical.


<a name="park">

## PARK

**[[/amusement_parks/park|http://www.freebase.com/amusement_parks/park]]**


### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names or aliases of the amusement parks match on both the sources.

* ***opened_match***: There is an *opened_match* if the park’s opened date (year is enough) listed in Freebase property /amusement_parks/park/opened (Opened) matches with the opened date on the other source.

* ***closed_match***: There is a *closed_match* if the park’s closed date (year is enough) listed in Freebase property /amusement_parks/park/closed (Closed) matches with the closed date on the other source.

* ***rides_match***: There is a *rides_match* if at least one of the park’s rides listed in Freebase property /amusement_parks/park/rides (Rides) matches with the rides on the other source.

* ***owner_match***: There is an *owner_match* if at least one of the park’s owners listed in Freebase property /amusement_parks/park/owner (Owner) or ([[business/asset/owners|http://www.freebase.com/business/asset/owners]] since it is a [[delegated property|http://wiki.freebase.com/wiki/Property_delegation]] ) matches with the owners on the other source.


### General guidelines for establishing identity between two Amusement Parks
Here are some typical patterns for determining identity of two amusement parks:

1. <a name="pattern46.1"></a> *name_match* and *opened_match* ([Example 1](#wiki-example46.1))

2. <a name="pattern46.2"></a> *name_match* and *closed_match* ([Example 2](#wiki-example46.2))

3. <a name="pattern46.3"></a> *name_match* and *rides_match* ([Example 3](#wiki-example46.3))

4. <a name="pattern46.4"></a> *name_match* and *owner_match* ([Example 4](#wiki-example46.4))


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
<a href="images/Example322park.jpg" target="_blank">
<img src="images/Example322park.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern46.4) Example 4: [[Permalink|https://www.carowinds.com/media-center/park-history]] Here the names of the amusement parks and their owners (business/asset/owners property value) match on both the sources. Hence the parks are identical.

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