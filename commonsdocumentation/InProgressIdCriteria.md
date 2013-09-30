## Table of Contents
1. [Politician](#wiki-politician)
2. [Issue](#wiki-issue)
3. [Employer](#wiki-employer)
4. [Business operation](#wiki-busoperation)
5. [Soccer Player](#wiki-socplayer)
6. [Organization](#wiki-organization)
7. [Olympic Athlete](#wiki-olyathlete)
8. [School](#wiki-school)
9. [Tv Program](#wiki-tvprogram)
10. [Park](#wiki-park)
11. [US State](#wiki-usstate)
12. [Animal Breed](#wiki-animalbreed)


<a name="politician"/>
## POLITICIAN

**[[/government/politician|http://www.freebase.com/government/politician]]**

### Features for establishing identity relationships

* _**name_match**_ : There is a _name_match_ if the names of the politicians or their aliases on both the sources match. The match may also be approximate due to the topics having politician's maiden names, nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* _**government_positions_held_match**_ : There is a _government_positions_held_match_ if at least one of the government positions and the position tenure listed in Freebase property /government/politician/government_positions_held (Government Positions Held) matches with the government positions on the other source.

* _**party_match**_: There is a _party_match_  if at least one of the politician’s affiliated political party listed in Freebase property /government/politician/party (Party) matches with the parties on the other source.

* _**election_campaigns_match**_: There is an _election_campaign_match_  if at least one of the election campaigns listed in Freebase property /government/politician/election_campaigns (Election campaigns) matches with the election campaigns on the other source.

* _**legislative_committees_served_on_match**_ : There is a _legislative_committees_served_on_match_  if at least one of the politician’s legislative committees listed in Freebase property /government/politician/legislative_committees_served_on (Legislative committees served on) matches with the legislative committees on the other source.


### General guidelines for establishing identity between two politicians
Here are some typical patterns for determining identity of two politicians:


1. <a name="pattern43.1"></a> _name_match_ and _government_positions_held_match_
([Example 1](#wiki-example43.1))

2. <a name="pattern43.2"></a> _name_match_ and _party_match_ ([Example 2](#wiki-example43.2))

3. <a name="pattern43.3"></a> _name_match_ and _election_campaign_match_ . ([Example 3](#wiki-example43.3))

4. <a name="pattern43.4"></a> _name_match_ and _legislative_committees_served_on_match_ . ([Example 4](#wiki-example43.4))

### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|https://www.freebase.com/people/person]] type are also applicable for establishing identity in type [[/government/politician|http://www.freebase.com/government/politician]].


### Examples

<br/><br/>
<a name="example43.1"/>
<a href="images/Example267politician.jpg" target="_blank">
<img src="images/Example267politician.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern43.1) Example 1: [[Permalink|http://trove.nla.gov.au/people/643625?c=people]] Here the names of the politicians and one of their government positions held by them match on both the sources. Hence the politicians are identical.

<br/><br/>

<a name="example43.2"/>
<a href="images/Example268politician.jpg" target="_blank">
<img src="images/Example268politician.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern43.2) Example 2: [[Permalink|http://www.forbes.com/lists/2005/11/GGD7.html]] Here the names of the politicians and their party affiliations match on both the sources. Hence the politicians are identical.

<br/><br/>
<a name="example43.3"/>
<a href="images/Example269politician.jpg" target="_blank">
<img src="images/Example269politician.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern43.3) Example 3: [[Permalink|http://www.biography.com/people/bob-barr-377166]] Here the names of the politicians and one of their election campaigns match on both the sources. Hence the politicians are identical.

<br/><br/>
<a name="example43.4"/>
<a href="images/Example270politician.jpg" target="_blank">
<img src="images/Example270politician.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern43.4) Example 4: [[Permalink|http://ballotpedia.org/wiki/index.php/Christopher_Bray]] Here the names of the politicians and one of their committees match on both the sources. Hence the politicians are identical.

<a name="issue"/>
## ISSUE

**[[/business/issue|http://www.freebase.com/business/issue]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the business issues’ names match on both the sources. Sometimes issue names may include or exclude parts such as “common”, “stock”, “share” etc. For ex: “GE share’ vs “General Electric Co Common Stock”.

* _**issuer_match**_: There is an _issuer_match_ if the business issuer which issued the issue listed in Freebase property /business/issue/issuer (Issuer) matches on both the sources. 

* _**type_of_issue_match**_: There is a ''type_of_issue_match'' if the business issue type listed in freebase property/issue/type_of_issue(Type of Issue) is same on both the sources.

* _**trading_symbol_match**_: There is a _trading_symbol_match_ if the business trading symbol listed in Freebase property /business/issue/trading_symbol (Trading symbol) matches with the trading symbol on the other source.

* _**holders_match**_: There is a _holders_match_ if at least one of the issue holders listed on Freebase property /business/issue/holder (Holders) matches on both the sources.

* _**first_issued_match**_ : There is a _first_issued_match_ if the date (year is enough) that the issue was first issued on matches with the date on the other source.

* _**cancellation_date_match**_ : There is a _cancellation_date_match_ if the date (year is enough) that the issue was cancelled on matches with the date on the other source.

### General guidelines for establishing identity between two business issues  
Here are some typical patterns for determining identity of business issues:

1. <a name="pattern35.1"></a> _name_match_ and _issuer_match_ and _type_of_issue_match_. ([Example 1](#wiki-example35.1))

2. <a name="pattern35.2"></a> _name_match_ and _trading_symbol_match_ ([Example 2](#wiki-example35.2))

3. <a name="pattern35.3"></a> _name_match_ and _holders_match_ ([Example 3](#wiki-example35.3))

4. <a name="pattern35.4"></a> _name_match_ and _first_issued_match_ ([Example 4](#wiki-example35.4))

5. <a name="pattern35.5"></a> _name_match_ and _cancellation_date_match_ ([Example 5](#wiki-example35.5))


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


<a name="employer"/>
## EMPLOYER

**[[/business/employer|http://www.freebase.com/business/employer]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the employer names or aliases match on both the sources. Sometimes the names may be abbreviated such as IBM vs International Business Machines.

* _**employee_match**_: There is an _employee_match_ if at least one of the employees and their tenures or titles listed in Freebase property /business/employer/employees (Employees and other personnel) match on both the sources.

### General guidelines for establishing identity between two Employers
Here are some typical patterns for determining identity of employers:

1. <a name="pattern37.1"></a> _name_match_ and _employee_match_. ([Example 1](#wiki-example37.1))

### Examples

<br/><br/>
<a name="example37.1"/>
<a href="images/Example275employer.jpg" target="_blank">
<img src="images/Example275employer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern37.1) Example 1: [[Permalink|http://www.crunchbase.com/company/radar-networks]] Here the names of the employers and few of their employees and their titles match on both the sources. Hence the employers are identical.


<a name="busoperation">

## BUSINESS OPERATION

**[[/business/business_operation|http://www.freebase.com/business/business_operation]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the business operation names or aliases match on both the sources. Sometimes the names may be abbreviated such as PWC vs PricewaterhouseCoopers.

* _**major_customer_match**_: There is a _major_customer_match_ if at least one of the big customers of the business operation listed in Freebase property /business/business_operation/major_customer (Major customer) matches with the customers on the other  source.

* _**industry_match**_: There is an _industry_match_ if the industry that the business operation operates in listed in Freebase property /business/business_operation/industry (Industry) matches with the industry on the other source.

* _**competitive_space_match**_: There is a competitive_space_match if the business operation has brands and products in a competitive space listed in Freebase property /business/business_operation/competitive_space (Competitive space) and it matches with the competitive space on the other source. 


### General guidelines for establishing identity between two Business Operations
Here are some typical patterns for determining identity of two Business Operations:

1. <a name="pattern38.1"></a> _name_match_ and _major_customer_match_
([Example 1](#wiki-example38.1))

2. <a name="pattern38.2"></a> _name_match_ and _industry_match_
([Example 2](#wiki-example38.2))

3. <a name="pattern38.3"></a> _name_match_ and _competitive_space_match_ ([Example 3](#wiki-example38.3))


### Examples

<br/><br/>
<a name="example38.1"/>
<a href="images/Example276busoperation.jpg" target="_blank">
<img src="images/Example276busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern38.1) Example 1: [[Permalink|http://www.mondeca.com/Clients]] Here the names of the business operations and their major customers match on both the sources. Hence the business operations are identical.


<br/><br/>
<a name="example38.2"/>
<a href="images/Example277busoperation.jpg" target="_blank">
<img src="images/Example277busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern38.2) Example 2: [[Permalink|https://www.ubisoftgroup.com/en-us/about_ubisoft/world_presence/studio_toronto.aspx]] Here the names of the business operations and their industries match on both the sources. Hence the business operations are identical.

<br/><br/>
<a name="example38.3"/>
<a href="images/Example278busoperation.jpg" target="_blank">
<img src="images/Example278busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern38.3) Example 3: [[Permalink|http://www.npsp.com/]] Here the names of the business operations and their competitive spaces match on both the sources. Hence the business operations are identical.

<a name="socplayer">
## SOCCER PLAYER

**[[/soccer/football_player|http://www.freebase.com/soccer/football_player]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names or aliases of football players match on both the sources. The match may also be approximate due to the topics having player nicknames, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* _**matches_played**_: There is a _matches_played_match_ if at least one of the matches played by the player listed in Freebase property /soccer/football_player/matches_played (Matches played) match on both the sources.

* _**transfers_match**_: There is a _transfers_match_ if at least one of the player's selling or purchasing teams listed in Freebase property /soccer/football_player/transfers (Transfers) matches with the selling or purchasing teams on the other source.

* _**loans_match**_: There is a _loans_match_ if at least one of the player’s lending or borrowing teams listed in Freebase property /soccer/football_player/loans (Loans) matches with the lending or borrowing teams on the other source. 

* _**goals_scored_match**_: There is a _goals_scored_match_ if at least one of the goals scored by the player listed in Freebase property /soccer/football_player/goals_scored (Goals scored) matches with the goals on the other source.

* _**disciplinary_action_match**_: There is a _disciplinary_action_match_ if at least one of the disciplinary actions taken against the player listed in Freebase property /soccer/football_player/disciplinary_action (Disciplinary action) matches with the disciplinary actions on the other source.

### General guidelines for establishing identity between two Soccer Football Players
Here are some typical patterns for determining identity of soccer football players:

1. <a name="pattern40.1"></a>  _name_match_ and _matches_played_match_ . ([Example 1](#wiki-example40.1))

2. <a name="pattern40.2"></a> _name_match_ and _transfers_match_ . ([Example 2](#wiki-example40.2))

3. <a name="pattern40.3"></a> _name_match and _loans_match_ . ([Example 3](#wiki-example40.3))

4. <a name="pattern40.4"></a> _name_match_ and _goals_scored_match_ . ([Example 4](#wiki-example40.4))

5. <a name="pattern40.5"></a> _name_match_ and _disciplinary_action_match_ . ([Example 5](#wiki-example40.5))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /soccer/football_player:
* [[/people/person|http://www.freebase.com/people/person]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/people-person-id_criteria]] .
* [[/sports/pro_athlete|http://www.freebase.com/sports/pro_athlete]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/sports-athlete-id_criteria]].

### Examples

<br/><br/>
<a name="example40.1"/>
<a href="images/Example281socplayer.jpg" target="_blank">
<img src="images/Example281socplayer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern40.1) Example 1: [[Permalink|http://www.fifa.com/worldcup/archive/southafrica2010/players/player=303034/index.html]] Here the names of the soccer football players and several of their played matches match on both the sources. Hence the soccer football players are identical.

<br/><br/>
<a name="example40.2"/>
<a href="images/Example280socplayer.jpg" target="_blank">
<img src="images/Example280socplayer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern40.2) Example 2: [[Permalink|http://arshavin.eu/en/page.php?id=1]] Here the names of the soccer football players and their transfer information match on both the sources. Hence the soccer football players are identical.

<br/><br/>
<a name="example40.3"/>
<a href="images/Example282socplayer.jpg" target="_blank">
<img src="images/Example282socplayer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern40.3) Example 3: [[Permalink|http://www.skysports.com/football/player/0,,11668_211367,00.html]] Here the names of the soccer football players and the clubs that loaned them match on both the sources. Hence the soccer football players are identical.

<br/><br/>
<a name="example40.4"/>
<a href="images/Example283socplayer.jpg" target="_blank">
<img src="images/Example283socplayer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern40.4) Example 4: [[Permalink|http://www.davedavies.co.uk/products/Alan-Taylor.html]] Here the names of the soccer football players and few of the goals they scored match on both the sources. Hence the soccer football players are identical.

<br/><br/>
<a name="example40.5"/>
<a href="images/Example284socplayer.jpg" target="_blank">
<img src="images/Example284socplayer.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 5](#wiki-pattern40.5) Example 5: [[Permalink|http://www.gfdb.com/Player.7567.John-Heitinga.aspx
]] Here the names of the soccer football players and few of the goals they scored match on both the sources. Hence the soccer football players are identical.


<a name="organization">
## ORGANIZATION

**[[/organization/organization|http://www.freebase.com/organization/organization]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names of the organizations listed on both the sources are same or match approximately. Sometimes the names may be abbreviated. For ex. EU vs European Union or UN vs United Nations.

* _**headquarters_match**_: There is a _headquarters_match_ if the organization headquarters address (including city, state, and country) listed in Freebase property /organization/organization/headquarters (Headquarters) matches with the headquarters address on the other source.

* _**date_founded_match**_: There is a _date_founded_match_ if the organization founding date listed in Freebase property /organization/organization/date_founded (Date founded) matches with the date on the other source.

* _**place_founded_match**_: There is a _place_founded_match_ if the organization founded place listed in Freebase property /organization/organization/place_founded (Place founded) matches with the place on the other source.

* _**founders_match**_: There is a _founders_match_ if at least one of the organization founders listed in Freebase property /organization/organization/founder (Founder) matches with the founders on the other source.

* _**board_members_match**_: There is a _board_members_match_ if at least one of the organization board members listed in Freebase property /organization/organization/board_members (Board members) matches with the board members on the other source.

* _**involved_in_merger_match**_: There is an _involved_in_merger_match_ if the organization  merger information listed in Freebase property /organization/organization/involved_in_merger  (Involved in merger) matches with the merger information on the other source.

* _**product_of_merger_match**_: There is a _product_of_merger_match_ if the organization has been created from a merger of organizations and merger information listed in Freebase property /organization/organization/product_of_merger (Product of merger) matches with the merger information on the other source.

* _**email_match**_: There is an _email_match_ if at least one of the organization emails listed in Freebase property /organization/organization/email (Email) matches with the emails on the other source.

* _**phone no_match**_: There is a _phone_no_match_ if at least one of the organization phone numbers listed in Freebase property /organization/organization/phone_number (Phone number) matches with the phone number on the other source.

* _**spun_off_from_match**_: There is a _spun_off_from_match_ if the organization has spun off from another organization and spun off information listed under Freebase property /organization/organization/spun_off_from (Spun Off from) matches with the information on the other source.

* _**spin_off_match**_: There is a _spin_off_match_ if at least one of the organizations that has spun off listed in Freebase property /organization/organization/spin_off (Spin Off) matches with the spun off organization on the other source.

* _**parent_match**_: There is a _parent_match_ if the parent organization listed in Freebase property /organization/organization/parent (Parent) matches with the parent organization on the other source.

* _**child_match**_: There is a _child_match_ if the child organization listed in Freebase property /organization/organization/child (Child) matches with the child organization on the other source.

* _**previous_names_match**_: There is a  _previous_names_match_ if at least one of the organization’s previous names listed in Freebase property /organization/organization/previous_names (Previous names) matches with the previous names on the other source.

* _**locations_match**_: There is a  _locations_match_ if at least one of the organization locations such as offices, stores, outlets, plants, campuses listed in Freebase property /organization/organization/organization_locations (Organization_location) matches with the organization locations on the other source.

* _**acquired_by_match**_: There is an _acquired_by_match_ if the organization has been acquired by another organization and the acquiring organization listed in Freebase property /organization/organization/acquired_by (Acquired_By) matches with the acquiring organization on the other source.

* _**organizations_acquired_match**_: There is an _organizations_acquired_match_ if at least one of the acquired organizations listed in Freebase property /organization/organization/companies_acuired (Organizations acquired) matches with the acquired organizations on the other source.

* _**leadership_match**_: There is a  _leadership_match_ if at least one of the organization leaders listed in Freebase property /organization/organization/leadership (Leadership) matches with the leaders on the other source.

* _**partnership_match**_: There is a _partnership_match_ if at least one of the organization partners listed in Freebase property /organization/organization/partnerships (Partnerships) match with the partners on the other source. 

* _**slogan_match**_: There is a _slogan_match_ if at least one of the company slogans listed in Freebase property /organization/organization/slogan (Slogan) match with the slogans on the other source.


### General guidelines for establishing identity between two Organizations  
Here are some typical patterns for determining identity of two Organizations:

1. <a name="pattern39.1"></a> _name_match_ and _headquarters_match_ . ([Example 1](#wiki-example39.1))
  
2. <a name="pattern39.2"></a> _name_match_ and _date_founded_match_ . ([Example 2](#wiki-example39.2))

3. <a name="pattern39.3"></a> _name_match_ and _place_founded_match_ . ([Example 3](#wiki-example39.3))

4. <a name="pattern39.4"></a> _name_match_ and _founders_match_ . ([Example 4](#wiki-example39.4))

5. <a name="pattern39.5"></a> _name_match_ and board_members_match_ . ([Example 5](#wiki-example39.5))  

6. <a name="pattern39.6"></a> _name_match_ and _involved_in_merger_match_ . ([Example 6](#wiki-example39.6))

7. <a name="pattern39.7"></a> _name_match_ and _product_of_merger_match_ . 
([Example 7](#wiki-example39.7))

8. <a name="pattern39.8"></a> _name_match_ and _email_match_ . ([Example 8](#wiki-example39.8)) 
 
9. <a name="pattern39.9"></a> _name_match_ and _phone_no_match_ . ([Example 9](#wiki-example39.9))

10. <a name="pattern39.10"></a> _name_match_ and _spun_off_from_match_ . ([Example 10](#wiki-example39.10))

11. <a name="pattern39.11"></a> _name_match_ and _spin_off_match_ . ([Example 11](#wiki-example39.11))

12. <a name="pattern39.12"></a> _name_match_ and _parent_match_ . ([Example 12](#wiki-example39.12))

13. <a name="pattern39.13"></a> _name_match_ and _child_match_ . ([Example 13](#wiki-example39.13))

14. <a name="pattern39.14"></a> _name_match_ and _previous_names_match_ . ([Example 14](#wiki-example39.14))

15. <a name="pattern39.15"></a> _name_match_ and _locations_match_ . ([Example 15](#wiki-example39.15))

16. <a name="pattern39.16"></a> _name_match_ and _acquired_by_match_ . ([Example 16](#wiki-example39.16))

17. <a name="pattern39.17"></a> _name_match_ and _acquired_match_ . ([Example 17](#wiki-example39.17))

18. <a name="pattern39.18"></a> _name_match_ and _leadership_match_ . ([Example 18](#wiki-example39.18))

19. <a name="pattern39.19"></a> _name_match_ and _partnership_match_ . ([Example 19](#wiki-example39.19))

20. <a name="pattern39.20"></a> _name_match_ and _slogan_match_ . ([Example 20](#wiki-example39.20))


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


<a name="olyathlete">

## OLYMPIC ATHLETE

**[[/olympics/olympic_athlete|http://www.freebase.com/olympics/olympic_athlete]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names or aliases of olympic athletes match on both the sources. Sometimes names may include nicknames, prefix/suffix, or maiden names.

* _**events_competed_in_match**_: There is an  _events_competed_in_match_ if at least one of the athlete’s olympic competing events listed in Freebase property /olympics/olympic_athlete/medals_won (Events Competed In) matches on both the sources.

* _**demonstration_medals_won_match**_: There is a  _demonstrations_medals_won_match_ if at least one of the athlete’s demonstration medals won listed in Freebase property /olympics/olympic_athlete/demonstration_medals_won (Demonstration medals won) matches with the demonstration medals on the other source.

* _**demonstration_events_competed_in_match**_: There is a _demonstration_events_competed_in_match_ if at least one of the demonstration events listed in Freebase property /olympics/olympic_athlete/demonstration_events_competed_in (Demonstration events competed in) matches with the demonstration events on the other source.  


### General guidelines for establishing identity between two Olympic Athletes
Here are some typical patterns for determining identity of olympic athletes:
 
1. <a name="pattern45.2"></a> _name_match_ and _events_competed_in_match_ ([Example 1](#wiki-example45.1)) 

2. <a name="pattern45.2"></a> _name_match_ and _demonstration_medals_won_match_ ([Example 2](#wiki-example45.2))

3. <a name="pattern45.3"></a> _name_match_ and _demonstration_events_competed_in_match_ ([Example 3](#wiki-example45.3))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /olympics/olympic_athlete:
* [[/people/person|http://www.freebase.com/people/person]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/people-person-id_criteria]] .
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

<a name="school">

## SCHOOL

**[[/education/school|http://www.freebase.com/education/school]]**

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names of the schools or their aliases listed on both the sources match. Sometimes school names may match approximately, may be localized or abbreviated.

* _**school_district_match**_: There is a _school_district_match_ if the school district listed in Freebase property /education/school/school_district matches with the school district on the other source.

* _**nces_school_ID_match**_: There is a _nces_school_id_match_ if the NCES school Id listed in Freebase property /education/school/nces_school_id (NCES School ID) matches with the NCES school Id on the other source.


### General guidelines for establishing identity between two Schools:  
Here are some typical patterns for determining identity of two Schools

1. <a name="pattern51.1"></a> _name_match_ and _school_district_match_ ([Example 1](#wiki-example51.1))

2. <a name="pattern51.2"></a> _name_match_ and _nces_school_ID_match_ ([Example 2](#wiki-example51.2))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /education/school:
* [[/education/educational_institution|http://www.freebase.com/education/educational_institution]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/education-educational_institution-id_criteria]] .
* [[/organization/organization|http://www.freebase.com/organization/organization]] type [[identity criteria|https://github.com/freebase-schema/freebase/wiki/organization-organization-id_criteria]].


### Examples

<br/><br/>
<a name="example51.1"/>
<a href="images/Example310school.jpg" target="_blank">
<img src="images/Example310school.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern51.1) Example 1: [[Permalink|http://www.cragmont.org/about-us/
]] Here the names of the schools and their school districts match on both the sources. Hence the schools are identical.

<br/><br/>
<a name="example51.2"/>
<a href="images/Example311school.jpg" target="_blank">
<img src="images/Example311school.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern51.2) Example 2: [[Permalink|http://alabama.webschoolpro.com/fairhope-high-school_AL0020020065/school-characteristics.html]] Here the names of the schools and their NCES school Ids match on both the sources. Hence the schools are identical.

<a name="tvprogram">

## TV PROGRAM

**[[/tv/tv_program|http://www.freebase.com/tv/tv_program]]**


### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_ if the names of the TV programs or aliases listed on both the sources are same or match approximately. For ex. Range Rider can be matched to The Range Rider.

* _**program_creator_match**_: There is a _program_creator_match_ if at least one of the creators of the TV program listed in Freebase property /tv/tv_program/program_creator (Program creator) matches with the creators on the other source.

* _**first_airdate_match**_: There is a _first_airdate_match_ if the TV program first aired date (down to the day level) listed in Freebase property /tv/tv_program/air_date_of_first_episode (Air date of first episode)  is same or closely matches with the date on the other source. Sometimes only the year may be available and if it matches on both sources, it is a match.

* _**final_airdate_match**_: There is a _final_airdate_match_ if the TV program final aired date (down to the day level) listed in Freebase property /tv/tv_program/air_date_of_final_episode (Air date of final episode) is same or closely matches with the date on the other source.

* _**tv_producer_match**_: There is a _tv_producer_match_ if at least one of the TV producers listed in Freebase property /tv/tv_program/tv_producer (TV Producer) matches with the TV producers on the other source.

* _**country_of_origin_match**_: There is a _country_of_origin_match_ if at least one of the TV program's countries of origin listed in Freebase property /tv/tv_program/country_of_origin (Country of origin) matches with the countries of origin on the other source.

* _**soundtrack_match**_: There is a _soundtrack_match_ if the TV program soundtrack listed in Freebase property /tv/tv_program/soundtrack (Soundtrack) matches with the soundtrack on the other source.

* _**regular_cast_match**_: There is a _regular_cast_match_ if at least one of the TV program starring actors listed in Freebase property /tv/tv_program/regular_cast (Regular acting performances) matches with the actors on the other source.

* _**personal_appearance_match**_: There is a _personal_appearance_match_ if at least one of the  non-acting appearance listed under Freebase property /tv/tv_program/regular_personal_appearances (Regular personal appearances) matches with the people on the other source.

* _**awards_match**_: There is an _awards_match_ if at least one of the nominations or awards (country/association, category, and year) received by the TV program matches with the nominations or awards on the other source.

* _**spun_off_from_match**_: There is a _spun_off_match_ if the spun-off TV program listed under Freebase property /tv/tv_program/spun_off (Spun-off from) is same as the spun-off tv program on the other source.

* _**spin_offs_match**_: There is a _spin_offs_match_ if at least one of the spin-off TV programs listed under Freebase property /tv/tv_program/spin_offs (Spin-offs) matches with the spin-off tv programs on the other source.

* _**episode_match**_: There is an _episode_match_ if at least one of the episodes listed in Freebase property ''/tv/tv_program/episodes'' (Episodes) match with the episodes on the other source. It is not enough to match only the episode numbers, the names must match in order to consider it as episode_match.

* _**theme_song_match**_: There is a _theme_song_match_ if at least one of the theme songs listed in Freebase property ''/tv/tv_program/theme_song'' (Theme song) match with the theme songs on the other source.

* _**writers_match**_: There is a _writers_match_ if at least one of the writers listed in Freebase property ''/tv/tv_program/recurring_writers'' (Recurring writers) matches with the writers on the other source.


### General guidelines for establishing identity between two TV Programs
TV programs should not be matched to other incompatible types such as books, TV episodes, TV seasons, film  (Not the TV movies such as 12 Angry Men, which are compatible), music videos, radio shows, TV networks. ([Example 14](#wiki-example25.14))

Here are some typical patterns for determining identity of two TV programs:

1. <a name="pattern25.1"></a> _name_match_ and _first_airdate_match_ and _country_of_origin_match_ . ([Example 1](#wiki-example25.1))

2. <a name="pattern25.2"></a> _name_match_ and _final_airdate_match_ and _country_of_origin_match_ . ([Example 2](#wiki-example25.2))

3. <a name="pattern25.3"></a> _name_match_ and _regular_cast_match_ . ([Example 3](#wiki-example25.3))

4. <a name="pattern25.4"></a> _name_match_ and _tv_producer_match_ . ([Example 4](#wiki-example25.4))

5. <a name="pattern25.5"></a> _name_match_ and _awards_match_ . ([Example 5](#wiki-example25.5))

6. <a name="pattern25.6"></a> _name_match_ and _soundtrack match_ . ([Example 6](#wiki-example25.6))

7. <a name="pattern25.7"></a> _name_match_ and _spin_offs_match_ . ([Example 7](#wiki-example25.7))

8. <a name="pattern25.8"></a> _name_match_ and _program_creator_match_ . ([Example 8](#wiki-example25.8))

9. <a name="pattern25.9"></a> _name_match_ and _spun_off_match_ . ([Example 9](#wiki-example25.9))

10. <a name="pattern25.10"></a> _name_match_ and _personal_appearance_match_ . ([Example 10](#wiki-example25.10))

11. <a name="pattern25.11"></a> _name_match_ and _episodes_match_ . ([Example 11](#wiki-example25.11))

12. <a name="pattern25.12"></a> _name_match_ and _theme_song_match_ . ([Example 12](#wiki-example25.12))

13. <a name="pattern25.13"></a> _name_match_ and _writers_match_ . ([Example 13](#wiki-example25.13))



### Examples

<br/><br/>
<a name="example25.1"/>
<a href="images/Example222tvprogram.jpg" target="_blank">
<img src="images/Example222tvprogram.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern25.1) Example 1: [[Permalink|http://www.tv.com/shows/dancing-with-the-stars-australia/]] Here the names of the TV programs, the dates (years) of their first release and their countries of origin match on both the sources. Hence the topics are identical.

<br/><br/>

<br/><br/>
<a name="example25.2"/>
<a href="images/Example223tvprogram.jpg" target="_blank">
<img src="images/Example223tvprogram.jpg" border="1" height="400" width="625">
</a>


<br/><br/>

[Pattern 2](#wiki-pattern25.2) Example 2:  [[Permalink|http://www.australiantelevision.net/whitecollarblue/whitecollarblue.html]] Here the names of the TV programs, the dates (years) for their final episode, and their countries of origin match on both the sources. Hence it is a match.

<br/><br/>

<a name="example25.3"/>
<a href="images/Example133tvprogram.jpg" target="_blank">
<img src="images/Example133tvprogram.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern25.3) Example 3: [[Permalink|http://www.imdb.com/title/tt0244926/]] Here the names of the TV programs and several of the regular cast actors match on both the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.4"/>
<a href="images/Example127tvprogram.jpg" target="_blank">
<img src="images/Example127tvprogram.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern25.4) Example 4: [[Permalink|http://www.imdb.com/title/tt0123357/]] Here the names of the TV programs and one of the program producers match on both the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.5"/>
<a href="images/Example40.jpg" target="_blank">
<img src="images/Example40.jpg" border="1" height="400" width="625">
</a>



<br/><br/>

[Pattern 5](#wiki-pattern25.5) Example 5: [[Permalink|http://www.imdb.com/title/tt0081863/]] Here the names of the TV programs and one of the award nominations match on both the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.6"/>
<a href="images/Example129tvprogram.jpg" target="_blank">
<img src="images/Example129tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 6](#wiki-pattern25.6) Example 6: [[Permalink|http://www.imdb.com/title/tt0108968/soundtrack]] Here the names of the TV programs and several track titles (tracks info from amazon) from their soundtracks match. Hence the TV programs are identical.

<br/><br/>

<a name="example25.7"/>
<a href="images/Example122tvprogram.jpg" target="_blank">
<img src="images/Example122tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 7](#wiki-pattern25.7) Example 7: [[Permalink|http://en.wikipedia.org/wiki/All_in_the_Family]] Here the names of the TV programs and several of the spin-off TV programs match on both the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.8"/>
<a href="images/Example125tvprogram.jpg" target="_blank">
<img src="images/Example125tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 8](#wiki-pattern25.8) Example 8: [[Permalink|http://www.imdb.com/title/tt0118298/]] Here the names of the TV programs and one of the program creators match on both the sources. Hence the tv programs are identical.

<br/><br/>

<a name="example25.9"/>
<a href="images/Example121tvprogram.jpg" target="_blank">
<img src="images/Example121tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 9](#wiki-pattern25.9) Example 9: [[Permalink|http://www.imdb.com/title/tt0111892/]] Here the names of the TV programs and the programs they were spun off from match on both the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.10"/>
<a href="images/Example124tvprogram.jpg" target="_blank">
<img src="images/Example124tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 10](#wiki-pattern25.10) Example 10: [[Permalink|http://www.imdb.com/title/tt0068120/]] Here the names of the TV programs match. Also several of the hosts listed in regular personal appearance property on Left Hand Side (LHS) match with the hosts on the Right Hand Side (RHS) source. Hence the TV programs are identical.

<br/><br/>

<a name="example25.11"/>
<a href="images/Example126tvprogram.jpg" target="_blank">
<img src="images/Example126tvprogram.jpg" border="1" height="400" width="625">


<br/><br/>

[Pattern 11](#wiki-pattern25.11) Example 11: [[Permalink|http://www.imdb.com/title/tt0462139/ Permalink] There is a name match and episodes name match between the sources. Hence the TV programs are identical.

<br/><br/>

<a name="example25.12"/>
<a href="images/Example176tvprogram.jpg" target="_blank">
<img src="images/Example176tvprogram.jpg" border="1" height="400" width="625">

<br/><br/>

[Pattern 12](#wiki-pattern25.12)  Example 12: [[Permalink|http://www.imdb.com/title/tt0066626/soundtrack]] Here the names of the TV programs and one of their theme songs match on both the sources. Hence it is a match.

<br/><br/>

<a name="example25.13"/>
<a href="images/Example177tvprogram.jpg" target="_blank">
<img src="images/Example177tvprogram.jpg" border="1" height="400" width="625">


<br/><br/>

[Pattern 13](#wiki-pattern25.13) Example 13: [[Permalink|http://www.imdb.com/title/tt0286486/fullcredits#cast]] Here the names of the TV programs and some of their writers match on both the sources. Hence it is a match.

<br/><br/>

This example needs to be changed to show imcompatibility
<span id="6.14"></span>[[File:Example130tvprogram.jpg|border|720px]]

<br/><br/>

Example 14: [[Permalink|http://www.imdb.com/title/tt0407304/]] Here the names of the topics match but their types are not compatible since the topic on LHS is about a TV program while RHS is a movie topic. Hence these topics can not be reconciled.

<a name="park">

## PARK

**[[/amusement_parks/park|http://www.freebase.com/amusement_parks/park]]**


### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the names or aliases of the amusement parks match on both the sources.

* _**opened_match**_: There is an _opened_match_ if the park’s opened date (year is enough) listed in Freebase property /amusement_parks/park/opened (Opened) matches with the opened date on the other source.

* _**closed_match**_: There is a _closed_match_ if the park’s closed date (year is enough) listed in Freebase property /amusement_parks/park/closed (Closed) matches with the closed date on the other source.

* _**rides_match**_: There is a _rides_match_ if at least one of the park’s rides listed in Freebase property /amusement_parks/park/rides (Rides) matches with the rides on the other source.

* _**owner_match**_: There is an _owner_match_ if at least one of the park’s owners listed in Freebase property /amusement_parks/park/owner (Owner) or ([[business/asset/owners|http://www.freebase.com/business/asset/owners]] since it is a [[delegated property|http://wiki.freebase.com/wiki/Property_delegation]] ) matches with the owners on the other source.


### General guidelines for establishing identity between two Amusement Parks
Here are some typical patterns for determining identity of two amusement parks:

1. <a name="pattern46.1"></a> _name_match_ and _opened_match_ ([Example 1](#wiki-example46.1))

2. <a name="pattern46.2"></a> _name_match_ and _closed_match_ ([Example 2](#wiki-example46.2))

3. <a name="pattern46.3"></a> _name_match_ and _rides_match_ ([Example 3](#wiki-example46.3))

4. <a name="pattern46.4"></a> _name_match_ and _owner_match_ ([Example 4](#wiki-example46.4))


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

* _**name_match**_ : There is a _name_match_ if the names of the US States listed on both the sources match. Sometimes names may match approximately due to abbreviations or empirical names such as NC vs North Carolina or NY for New York.

* _**capital_name_match**_: There is a _capital_name_match_ if the US state capital listed in Freebase property /location/us_state/capital (Capital) matches with the capital on the other source.

### General guidelines for establishing identity between US States
Here are some typical patterns for determining identity of two US states:

1. <a name="pattern52.1"></a> name_match and capital_name_match ([Example 1](#wiki-example52.1))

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

* _**name_match**_: There is a _name_match_ if the names of the breed on both the sources are same or match approximately. 

* _**breed_of_match**_: There is a _breed_of_match_ if the animal listed in Freebase property /biology/animal_breed/breed_of (Breed of) matches with the animal on the other source.

* _**registered_with_match**_: There is a _registered_with_match_ if the registry that the animal breed registered with listed in Freebase property /biology/animal_breed/registered_with (Registered with) matches with the registry on the other source.

* _**place_of_origin_match**_: There is a _place_of_origin_match_ if the breed’s place of origin listed in Freebase property /biology/animal_breed/place_of_origin (Place of origin) matches with the place of origin on the other source.

### General guidelines for establishing identity between two animal breeds
Here are some typical patterns for determining identity of two animal breeds:

1. <a name="pattern47.1"></a> _name_match_ and _breed_of_match_ 
([Example 1](#wiki-example47.1))

2. <a name="pattern47.2"></a> _name_match_ and _registered_with_match_ ([Example 2](#wiki-example47.2))

3. <a name="pattern47.3"></a> _name_match_ and _place_of_origin_match_ 
([Example 3](#wiki-example47.3))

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