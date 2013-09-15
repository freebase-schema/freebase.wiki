## Politician Identity Criteria

### Features for establishing identity relationships

* _**name_match**_ : There is a _name_match_ if the names of the politicians or their aliases on both the sources match. The match may also be approximate due to the topics having politician’s maiden names, nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* _**government_positions_held_match**_ : There is a _government_positions_held_match_ if at least one of the government positions and the position tenure listed in Freebase property /government/politician/government_positions_held (Government Positions Held) matches with the government positions on the other source.

* _**party_match**_: There is a _party_match_  if at least one of the politician’s affiliated political parties listed in Freebase property /government/politician/party (Party) matches with the parties on the other source.

* _**election_campaigns_match**_: There is an _election_campaign_match_  if at least one of the election campaigns listed in Freebase property /government/politician/election_campaigns (Election campaigns) matches with the election campaigns on the other source.

* _**legislative_committees_served_on_match**_ : There is a _legislative_committees_served_on_match_  if at least one of the politician’s legislative committees listed in Freebase property /government/politician/legislative_committees_served_on (Legislative committees served on) matches with the legislative committees on the other source.


### General guidelines for establishing identity between two politicians
Here are some typical patterns for determining identity of two politicians:


1. <a name="pattern43.1"></a> _name_match_ and _government_positions_held_match_ ([Example 1](#wiki-example43.1))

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