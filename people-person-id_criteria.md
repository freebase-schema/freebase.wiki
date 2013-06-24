## Identity Criterion for Person type  
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/people/person|http://www.freebase.com/people/person]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships

* _**name_match**_: There is a _name_match_ if the name of a person or their aliases on both the sources match. The match may also be approximate due to the topics frequently using person’s maiden names, nick names, missing/extra middle names, prefix/suffix (such as Jr., Sr.), initials, or names in different languages.

* _**image_match**_: There is an _image_match_ if the images on both sources look like the same person.

* _**place_of_birth_match**_: There is a _place_of_birth_match_ if the place of birth of the person (down to the city level) listed in Freebase property /people/person/place_of_birth matches with the place on the other source.

* _**date_of_birth_match**_: There is a _date_of_birth_match_ if the date of birth of the person (to the day level) listed in Freebase property /people/person/date_of_birth matches with the date (to the day level) on the other source.

* _**place_of_death_match**_: There is a _place_of_death_match_ if the place of death (down to the city level) of the person listed in Freebase topic matches with the place on the other source.

* _**date_of_death_match**_: There is a _date_of_death_match_ if the date of death of the person (to the day level) from Freebase topic matches with the date (to the day level) on the other source.

* **_places_lived_match_**: There is a _places_lived_match_ if one or more places that the person lived in, listed under the Freebase property /people/person/place_lived are the same places on the other source.

* _**education_match**_: There is an _education_match_ if one or more of the schools (with years) attended by the person listed in the Freebase property /people/person/education matches with the schools and attending years on the other source. Sometimes if the years are approximate or missing, but the schools match completely, it is a match.

* _**employment_match**_: There is an _employment_match_ if one or more records from employment history (employers, job titles such as Visual Graphic Artist and respective years) listed in Freebase property /people/person/employment_history match with the employer, job titles and years on the other source. Sometimes the years or titles may match approximately or will be missing.

* **_works_match_**: There is a _works_match_ if any creative work such as art, music, software, movie done by the person match with the creative works on the other source.

* _**profession_match**_: There is a _profession_match_ if the profession of the person listed in Freebase property /people/person/profession (such as Artist, Singer, Actor, Politician, Composer, Entrepreneur) matches with the profession on the other source.

* _**achievements_match**_: There is an _achievements_match_ if one or more of the achievements or awards (such as major awards, noble prize, honors, company founder, discoveries, patents) achieved by the person listed in Freebase topic match with the achievements listed on the other source.

## General guidelines for establishing identity between two persons
Real persons should not be matched to fictional characters ([Example 11](#wiki-example11)).

Here are some typical patterns for determining identity of two persons:

1. <a name="pattern1"></a> _name_match_ and _image_match_ ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> _name_match_ and _date_of_birth_match_ ([Example 2](#wiki-example2), [Example 3](#wiki-example3)). ([Example 4](#wiki-example4) for counterexample)
1. <a name="pattern3"></a> _name_match_ and _date_of_death_match_ ([Example 5](#wiki-example5))
1. <a name="pattern4"></a> _name_match_ and _works_match_ ([Example 6](#wiki-example6))
1. <a name="pattern5"></a> _name_match_ and _profession_match_ and _education_match_ ([Example 7](#wiki-example7))
1. <a name="pattern6"></a> _name_match_ and _profession_match_ and _employment_match_ ([Example 8](#wiki-example8))
1. <a name="pattern7"></a> _name_match_ and _achievements_match_ ([Example 9](#wiki-example9), [Example 10](#wiki-example10))


### Examples 

<br/><br/>
<a name="example1"></a>
<a href="images/Example9.png" target="_blank">
 <img src="images/Example9.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1. Here we have a matching image on both the sources. So it is the same person.

<br/><br/>
<a name="example2"></a>
<a href="images/Example70.jpg" target="_blank">
 <img src="images/Example70.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2 [[Permalink|http://en.wikipedia.org/wiki/Martin_Adams]]: Here the name, and full date of birth (to the day level) match for the person on both the sources. Hence the persons are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example105person.jpg" target="_blank">
 <img src="images/Example105person.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 3 [[Permalink|http://www.enotes.com/emma-jung-rauschenbach-reference/emma-jung-rauschenbach]]: Here the names on Left Hand Side (LHS) and Right Hand Side (RHS) topics match partially, since LHS uses her married name while RHS has the maiden name. But since there is a full date of birth match, the persons are identical.

<br/><br/>
<a name="example4"></a>
<a href="images/Example10.png" target="_blank">
 <img src="images/Example10.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 4. Here both the sources have a name match, but the Google+ person’s date of birth is March 15, 1960 which contradicts the date of birth of the Freebase person (July 26, 1950). Hence these two persons are not identical.

<br/><br/>
<a name="example5"></a>
<a href="images/Example71.jpg" target="_blank">
 <img src="images/Example71.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 5 [[Permalink|http://en.wikipedia.org/wiki/Aubrey_Beardsley]]: Here the name, and complete date of death (to the day level) match for the person on both the sources. Hence the persons are identical.

<br/><br/>
<a name="example6"></a>
<a href="images/Example11.png" target="_blank">
 <img src="images/Example11.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 6.  In this example, Linkedin from LHS and IMDB from RHS both have matching name and cite the person's works on the “Ed, Edd ‘n’ Eddie” TV cartoon series. Hence the persons are identical.

<br/><br/>
<a name="example7"></a>
<a href="images/Example72.jpg" target="_blank">
 <img src="images/Example72.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 7 [[Permalink|http://www.linkedin.com/in/nicholaspaldino]]  Here the name, profession, and school attended with corresponding years match for the person between Linkedin from LHS and Freebase from RHS. Hence the persons are identical.

<br/><br/>
<a name="example8"></a>
<a href="images/Example75.jpg" target="_blank">
 <img src="images/Example75.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 8 [[Permalink|http://en.wikipedia.org/wiki/Betty_Holberton]] Here the name, profession and the employment history of the person match on LHS and RHS. Hence the persons are identical.

<br/><br/>
<a name="example9"></a>
<a href="images/Example74.jpg" target="_blank">
 <img src="images/Example74.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 9 [[Permalink|http://en.wikipedia.org/wiki/John_Pople]] Here the name, profession and the achievements (noble prize and year) of the person match on both the sources. Hence the persons are identical.

<br/><br/>
<a name="example10"></a>
<a href="images/Example73.jpg" target="_blank">
 <img src="images/Example73.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 10 [[Permalink|http://en.wikipedia.org/wiki/Jack_Dorsey]]  Here the name, profession and the achievement (Twitter Founder) match for the person on both the sources. Hence the persons are identical.

<br/><br/>
<a name="example11"></a>
<a href="images/Example15.jpg" target="_blank">
 <img src="images/Example15.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
Example 11. Here the topic on the LHS is about the real person, while the RHS topic is about a fictional character (a fictional depiction of the person on the LHS). A real person should be matched to the real person only, not to fictional character. Hence these topics are not identical.