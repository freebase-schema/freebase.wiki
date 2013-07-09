##Identity Criterion for Athlete type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/sports/pro_athlete|http://www.freebase.com/sports/pro_athlete]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_  if the names or aliases of the athletes match on both the sources. Sometimes athlete names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* _**team_match**_: There is a _team_match_ if at least one of the athlete teams listed in Freebase property /sports/pro_athlete/teams (Teams) matches with the teams on the other source. Very frequently the team information in Freebase topics may come from properties in different sports schemas (such as /basketball/basketball_player/team,  /american_football/football_player/current_team, /soccer/football_player/current_team)

* _**hall_of_fame_match**_: There is a _hall_of_fame_match_ if at least one of the athlete hall of fame information (hall kind and year) matches with the hall of fame information on the other source.
**'''''awards_match''''': There is an ''awards_match'' if at least one of the received awards  (including country/association, category and years) or nominations matches with the awards or nominations on the other source.

## General guidelines for establishing identity between two Athletes
Here are some typical patterns for determining identity of two athletes:

1. <a name="pattern1"></a> _name_match_ and _hall_of_fame_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _team_match_. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and _awards_match_. ([Example 3](#wiki-example3))


### Additional Patterns and Features
Identity features, Patterns and Examples for following types are also applicable for establishing identity relationships in type [[/sports/pro_athlete|http://www.freebase.com/sports/pro_athlete]]:
* [[/people/person|http://www.freebase.com/people/person]] type [[identity criteria|people-person-id_criteria]] .
* types for different kind of sports persons schema such as [[/basketball/basketball_player|http://www.freebase.com/basketball/basketball_player]], [[/american_football/football_player|http://www.freebase.com/american_football/football_player]], [[/tennis/tennis_player|http://www.freebase.com/tennis/tennis_player]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example165athlete.jpg" target="_blank">
 <img src="images/Example165athlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1)  Example 1: [[Permalink|http://www.gostanford.com/sports/w-baskbl/mtt/vanderveer_tara00.html]] Here the names of the athletes and their Hall of Fame information match on both the sources. Hence the athletes are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example184athlete.jpg" target="_blank">
 <img src="images/Example184athlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2)  Example 2: [[Permalink|http://www.carltonfc.com.au/players/playerprofile/kanelucas/tabid/7854/playerid/21599/category/senior/season/2012/selected/bio/default.aspx]] Here the names of the athletes and their teams match. Hence the athletes are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example183athlete.jpg" target="_blank">
 <img src="images/Example183athlete.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3)  Example 3: [[Permalink|http://www.basketball-reference.com/players/o/olajuha01.html]] Here the names of the athletes and several of the awards received match on both the sources. Hence the athletes are identical.

<br/><br/>