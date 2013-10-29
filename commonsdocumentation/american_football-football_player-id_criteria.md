##Identity Criterion for American Football Player type


###Features for establishing identity relationships
* ***name_match***: There is a *name_match* if the names of the football players or their aliases on both the sources match. The match may also be approximate due to the topics using football players' nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), or initials.
* ***current_team_match***: There is a *current_team_match* if the player’s current team listed in Freebase property /american_football/football_player/current_team (Current Team) is same on both the sources.
* ***former_team_match***:  There is a *former_team_match*  if at least one of the player’s previous teams listed in Freebase property /american_football/football_player/former_teams (Former Teams) matches with the teams on the other source.

### General guidelines for establishing identity between two American Football Players
Here are some typical patterns for determining identity of american football players:


1. <a name="pattern1"></a> *name_match* and *current_team_match*. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *former_team_match*. ([Example 2](#wiki-example2))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type /american_football/football_player:
* [[/people/person id criteria|people-person-id_criteria]].
* [[/sports/pro_athlete id criteria|sports-pro_athlete-id_criteria]] .


### Examples

<br/><br/>
<a name="example1"/>
<a href="images/Example218amefootplayer.png" target="_blank">
 <img src="images/Example218amefootplayer.png" border="1" height="400" width="625">
</a>


<br/><br/>

[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://espn.go.com/nfl/player/_/id/5615/matt-schaub]] Here the names of the football players and their current teams match on both the sources. Hence the american football players are identical.

<br/><br/>
<a name="example2"/>
<a href="images/Example219amefootplayer.png" target="_blank">
 <img src="images/Example219amefootplayer.png" border="1" height="400" width="625">
</a>
<br/><br/>

[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.aeispeakers.com/speakerbio.php?SpeakerID=1044]] Here the names of the football players and their former teams match on both the sources. Hence the american football players are identical.