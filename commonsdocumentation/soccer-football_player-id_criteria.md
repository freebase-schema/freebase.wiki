## Identity Criterion for Football Player type
---
### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names or aliases of football players match on both the sources. The match may also be approximate due to the topics having player nicknames, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* ***matches_played***: There is a *matches_played_match* if at least one of the matches played by the player listed in Freebase property /soccer/football_player/matches_played (Matches played) match on both the sources.

* ***transfers_match***: There is a *transfers_match* if at least one of the player’s selling or purchasing teams listed in Freebase property /soccer/football_player/transfers (Transfers) matches with the selling or purchasing teams on the other source.

* ***loans_match***: There is a *loans_match* if at least one of the player’s lending or borrowing teams listed in Freebase property /soccer/football_player/loans (Loans) matches with the lending or borrowing team on the other source. 

* ***goals_scored_match***: There is a *goals_scored_match* if at least one of the goals scored by the player listed in Freebase property /soccer/football_player/goals_scored (Goals scored) matches with the goals on the other source.

* ***disciplinary_action_match***: There is a *disciplinary_action_match* if at least one of the disciplinary actions taken against the player listed in Freebase property /soccer/football_player/disciplinary_action (Disciplinary action) matches with the disciplinary action on the other source.

### General guidelines for establishing identity between two Soccer Football Players 
Here are some typical patterns for determining identity of soccer football players:

1. <a name="pattern40.1"></a>  *name_match* and *matches_played_match* . ([Example 1](#wiki-example40.1))

2. <a name="pattern40.2"></a> *name_match* and *transfers_match* . ([Example 2](#wiki-example40.2))

3. <a name="pattern40.3"></a> *name_match* and *loans_match* . ([Example 3](#wiki-example40.3))

4. <a name="pattern40.4"></a> *name_match* and *goals_scored_match* . ([Example 4](#wiki-example40.4))

5. <a name="pattern40.5"></a> *name_match* and *disciplinary_action_match* . ([Example 5](#wiki-example40.5))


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

[Pattern 5](#wiki-pattern40.5) Example 5: [[Permalink|http://www.gfdb.com/Player.7567.John-Heitinga.aspx]] Here the names of the soccer football players and few of the goals they scored match on both the sources. Hence the soccer football players are identical.