## Identity Criterion for American Football Team type


### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names or aliases of football teams  match on both the sources.

* ***current_head_coach_match***: There is a *current_head_coach_match* if the team’s current head coach listed in Freebase property /american_football/football_team/current_head_coach (Current head coach) matches with the head coach on the other source.

* ***current_roster_match***: There is a *current_roster_match* if at least one of the team’s current players listed in Freebase property /american_football/football_team/current_roster (Current roster) matches with the current players on the other source.

* ***historical_roster_match***: There is a *historical_roster_match* if at least one of the team’s previous players listed in Freebase property /american_football/football_team/historical_roster (Historical roster) matches with the previous players on the other source.

* ***historical_coaching_staff_match***: There is a *historical_coaching_staff_match* if at least one of the team’s previous coaches listed in Freebase property /american_football/football_team/historical_coaching_staff (Historical coaching staff) matches with the previous coaches on the other source.


### General guidelines for establishing identity between two American Football Teams
Here are some typical patterns for determining identity of american football teams:

1. <a name="pattern1"></a> *name_match* and *current_head_coach_match*.
([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *current_roster_match*.
([Example 2](#wiki-example2))
1. <a name="pattern3"></a> *name_match* and *historical_roster_match*.
([Example 3](#wiki-example3))
1. <a name="pattern4"></a> *name_match* and *historical_coaching_staff_match*.
([Example 4](#wiki-example4))


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example211americanfootballteam.jpg" target="_blank">
 <img src="images/Example211americanfootballteam.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.jmusports.com/SportSelect.dbml?&DB_OEM_ID=14400&SPID=8113&SPSID=71030]] Here the names of the football teams and their head coaches match on both the sources. Hence the football teams are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example224americanfootballteam.jpg" target="_blank">
 <img src="images/Example224americanfootballteam.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.lasvegaslocos.com/team/players/]] Here the names of the football teams and few of their current players on the roster match on both the sources. Hence the football teams are identical. 

<br/><br/>
<a name="example3"></a>
<a href="images/Example225americanfootballteam.jpg" target="_blank">
 <img src="images/Example225americanfootballteam.jpg" border="1" height="400" width="625">
</a>



<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.worldleagueofamericanfootball.com/id11.html]] Here the names of the football teams and some of their historical players match on both the sources. Hence the football teams are identical.


<br/><br/>
<a name="example4"></a>
<a href="images/Example256americanfootballteam.jpg" target="_blank">
 <img src="images/Example256americanfootballteam.jpg" border="1" height="400" width="625">
</a>



<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://www.chargers.com/team/history/coaches.html]] Here the names of the football teams and some of their historical coaches match on both the sources. Hence the football teams are identical.***