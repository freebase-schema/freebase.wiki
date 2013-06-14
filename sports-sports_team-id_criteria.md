## Identity Criterion for Sports Team type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|https://github.com/freebase-schema/freebase/wiki/Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/sports/sports_team|https://www.freebase.com/sports/sports_team]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships
* _**name_match**_: There is a _name_match_ if both the sources have the matching names for the sports team. Sometimes names may match approximately due to abbreviations, and foreign language translations.

* _**founded_date_match**_: There is a _founded_date_match_, if the team founded date (year is enough) listed in Freebase property /sports/sports_team/founded matches with the date on the other  source.

* _**sport_match**_: There is a _sport_match_, if the team sport listed in Freebase property /sports/sports_team/sport (Sport) matches with the sport on the other source.

* _**sports_team_location_match**_: There is a _sports_team_location_match_, if the team location (city, state and country) listed in Freebase property /sports/sports_team/location (Sports Team Location) matches with the location on the other source.

* _**member_of_league_match**_: There is a _member_of_league_match_, if the team is a member of leagues listed in Freebase property /sports/sports_team/league (Member of) and at least one of the leagues matches with the leagues on the other source.

* _**championship_match**_: There is a _championship_match_ if at least one of the championship events listed in Freebase property /sports/sports_team/championships (Championships) matches with the championships on the other source.

* _**roster_match**_: There is a _roster_match_ if at least one of the team players listed in Freebase property /sports/sports_team/roster (Roster) matches with the team players on the other source.

* _**coach_match**_: There is a _coach_match_ if at least one of the team coaches listed in Freebase property /sports/sports_team/coaches (Coaches) matches with the team coaches on the other source.

* _**arena_stadium_match**_: There is an _arena_stadium_match_ if at least one of the team stadiums listed in Freebase property /sports/sports_team/arena_stadium (Arena/Stadium) matches with the team arena/stadiums on the other source.


### General guidelines for establishing identity between two Sports Teams
Here are some typical patterns for determining identity of two sports teams:

1. <a name="pattern1"></a> _name_match_ and _sport_match_ and _sports_team_location_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and member_of_league_match. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and founded_date_match. ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> _name_match_ and championship_match. ([Example 4](#wiki-example4))
1. <a name="pattern5"></a> _name_match_ and _roster_match_. ([Example 5](#wiki-example5)) 
1. <a name="pattern6"></a> _name_match_ and _coach_match_. ([Example 6](#wiki-example6)) 
1. <a name="pattern7"></a> _name_match_ and _arena_stadium_match_. ([Example 7](#wiki-example7)) 


### Examples

<br/><br/>
<a name="example1"></a>
[[/images/Example187spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.superxv.com/Force/]] Here the names of the sports team, the sports they play and their locations match on both the sources. Hence teams are identical.

<br/><br/>
<a name="example2"></a>
[[/images/Example185spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.worldfootball.net/teams/torino-fc/]] Here the names of the teams, and one of their league memberships match. Hence the teams are identical.

<br/><br/>
<a name="example3"></a>
[[/images/Example162spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3:  [[Permalink|http://www.eintracht.de/english/company_club/eintracht_ev/]] Here the names of the sports teams and their founding years match on both the sources. Hence it is a match.

<br/><br/>
<a name="example4"></a>
[[/images/Example186spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://www.basketball-reference.com/teams/BLB/]] Here the names of the teams and one of the championships they have participated in match on both the sources. Hence the teams are identical.

<br/><br/>
<a name="example5"></a>
[[/images/Example161spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 5: [[Permalink|http://www.thestormers.co.za/default.asp]] Here the names of the sports teams and several of their team members match on both the sources. Hence it is a match.

<br/><br/>
<a name="example6"></a>
[[/images/Example191spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 6: [[Permalink|http://www.brumbies.com.au/Team/CoachProfiles.aspx]] Here the names of the teams and their head coaches match on both the sources. Hence the sports teams are identical.

<br/><br/>
<a name="example7"></a>
[[/images/Example192spoteam.jpg|frame|align=center]]

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 7: [[Permalink|http://www.realracingclub.es/el_club/]] Here the names of the sports teams and their stadium arenas match on both the sources. Hence the sports teams are identical.