## Identity Criterion for TV Actor type 
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|https://github.com/freebase-schema/freebase/wiki/Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/tv/tv_actor|http://www.freebase.com/tv/tv_actor]], please make edits directly to the features and guidelines below:

### Features for establishing identity relationships

* _**name_match**_ : There is a _name_match_ if the names of the TV actors or aliases on both the sources are same or an approximate match. Sometimes actor names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* _**starring_roles_match**_: There is a _starring_roles_match_ if at least one of the actor’s starring TV program performances listed in Freebase property /tv/tv_actor/starring_roles (Starring TV roles) matches with the performances on the other source.

* _**guest_roles_match**_: There is a _guest_roles_match_ if at least one of the actor’s guest TV program performances listed in Freebase property /tv/tv_actor/guest_roles (TV episode performances) matches with the guest performances on the other source.

* _**awards_match**_: There is an _awards_match_ if at least one of the nominations or awards (country/association, category and year) received by the actor listed in Freebase topic matches with the nominations or awards on the other source.


### General guidelines for establishing identity between two TV actors
Here are some typical patterns for determining identity of two TV actors:

1. <a name="pattern1"></a> _name_match_ and _starring_roles_match_. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _guest_roles_match_. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> _name_match_ and _awards_match_. ([Example 3](#wiki-example3))


### Additional Patterns and Features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/tv/tv_actor|http:///www.freebase.com/tv/tv_actor]].

<br/><br/>
### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example134tvactor.jpg" target="_blank">
 <img src="images/Example134tvactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1. [[Permalink|http://www.imdb.com/name/nm0498472/]] Here the actor names have variations in spellings between the sources and are matched using other known names. Also some of the TV programs that the actor has performed in also match. Hence the TV actors are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example135tvactor.jpg" target="_blank">
 <img src="images/Example135tvactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2. [[Permalink|http://www.imdb.com/name/nm0005577/]] In this example, the names of the actors match on both the sources. Also some of the guest TV appearances done by the actors match. Hence the TV actors are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example136tvactor.jpg" target="_blank">
 <img src="images/Example136tvactor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3. [[Permalink|http://www.imdb.com/name/nm1955294/awards]] Here the names of the actors and the award nominations for them match on both the sides. Hence the TV actors are identical.