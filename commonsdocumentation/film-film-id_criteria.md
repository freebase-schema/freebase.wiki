## Identity Criterion for Film type

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the films or aliases on both the sources are same. Some films may also have foreign translations for their names or may have been re-released with a different name. (For ex. “Mr Cat Poop” for [[As good as It Gets|http://www.imdb.com/title/tt0119822/]] or “Six Naked Pigs” for [[The Full Monty|http://www.imdb.com/title/tt0119164/]]).

* ***initial_release_date_match***: There is an *initial_release_date_match* if the film’s earliest release date (to the day level) listed in Freebase property /film/film/initial_release_date (Initial release date) matches with the date (to the day level) on the other source. Sometimes only the year may be available in which case if it matches, it is a match.

* ***director_match***: There is a *director_match* if at least one of the film directors listed in Freebase property /film/film/directed_by (Directed by) matches with the film directors on the other source.

* ***performances_match***: There is a *performances_match* if at least one of the starring actors listed in Freebase property /film/film/starring (Performances) matches with the actors on the other source.

* ***executive_produced_by_match***: There is an *executive_produced_by_match* if at least one of the executive film producers listed in Freebase property /film/film/executive_produced_by (Executive produced by) matches with the executive film producers on the other source.

* ***produced_by_match***: There is a *produced_by_match* if at least one of the film producers listed in Freebase property /film/film/produced_by (Produced by) matches with the film producers on the other source.

* ***casting_director_match***: There is a *casting_director_match* if at least one of the film casting directors listed in Freebase property /film/film/film_casting_director (Casting director) matches with the casting directors on the other source.

* ***cinematographer_match***: There is a *cinematographer_match* if at least one of the film cinematographers listed in Freebase property /film/film/cinematography (Cinematography) matches with the film cinematographers on the other source.

* ***screenplay_by_match***: There is a *screenplay_by_match* if at least one of the film writers listed in Freebase property /film/film/written_by (Screenplay by) matches with the film writers on the other source.

* ***edited_by_match***: There is an *edited_by_match* if at least one of the film editors listed in Freebase property /film/film/edited_by (Edited by) matches with the film editors on the other source.

* ***production_companies_match***: There is a *production_companies_match* if at least one of the film production companies listed in Freebase property /film/film/production_companies (Production companies) matches with the production companies on the other source.

* ***featured_song_match***: There is a *featured_song_match* if at least one of the film’s songs listed in Freebase property /film/film/featured_song (Featured song) matches with the songs on the other source.

* ***music_by_match***: There is a *music_by_match* if at least one of the film music contributors listed in Freebase property /film/film/music (Music by) matches with the persons on the other source.

* ***awards_match***: There is an *awards_match* if at least one of the awards (including country/association, category and years) or award nominations that the film received matches with the awards on the other source.

* ***poster_scene_match***: There is a *poster_scene_match* if the film poster or any other still shot from the film given in the freebase topic matches exactly with poster or shot on the other source.

* ***story_by_match***: There is a *story_by_match* if at least one of the film story contributors listed under Freebase property /film/film/story_by (Story  by) matches with the story contributors on the other source.

### General guidelines for establishing identity between two Films
Films should not be matched to other incompatible types such as books, or TV Programs. ([Example 17](#wiki-example17))

Here are some typical patterns for determining identity of two films:

1. <a name="pattern1"></a> *name_match* and *music_by_match* ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *awards_match* ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> *name_match* and *edited_by_match* ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> *name_match* and *initial_release_date_match* and *screenplay_by_match* ([Example 4](#wiki-example4), [Example 5](#wiki-example5))
1. <a name="pattern5"></a> *name_match* and *featured_song_match* ([Example 6](#wiki-example6))
1. <a name="pattern6"></a> *name_match* and *production_companies_match*  ([Example 7](#wiki-example7))
1. <a name="pattern7"></a> *name_match* and *cinematographer_match* ([Example 8](#wiki-example8))
1. <a name="pattern8"></a> *name_match* and *casting_director_match* ([Example 9](#wiki-example9))
1. <a name="pattern9"></a> *name_match* and *produced_by_match* ([Example 10](#wiki-example10))
1. <a name="pattern10"></a> *name_match* and *executive_produced_by_match* ([Example 11](#wiki-example11))
1. <a name="pattern11"></a> *name_match* and *performances_match* ([Example 12](#wiki-example12))
1. <a name="pattern12"></a> *name_match* and *director_match* ([Example 13](#wiki-example13), [Example 14](#wiki-example14))
1. <a name="pattern13"></a> *poster_scene_match* ([Example 15](#wiki-example15))
1. <a name="pattern14"></a> *name_match* and *initial_release_date_match* and *story_by_match* ([Example 16](#wiki-example16))

### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example81film.jpg" target="_blank">
 <img src="images/Example81film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.imdb.com/title/tt0083511/]] The name of the films and the name of the persons who gave music for the film, match on both the sources. Hence it is a match.

<br/><br/>
<a name="example2"></a>
<a href="images/Example85film.jpg" target="_blank">
 <img src="images/Example85film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.imdb.com/title/tt0183790/awards]] The name of the films and the nominations and awards received by the movie match on both the sources. Hence it is a match.

<br/><br/>
<a name="example3"></a>
<a href="images/Example87film.jpg" target="_blank">
 <img src="images/Example87film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.imdb.com/title/tt0310281/]] The name of the films and the movie editors match on both the sources. Hence it is a match.

<br/><br/>
<a name="example4"></a>
<a href="images/Example171film.jpg" target="_blank">
 <img src="images/Example171film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://www.imdb.com/title/tt0028772/]] The names of the films, initial release dates (years) and the names of the persons who wrote the screenplay match on both the sources. Hence it is a match.

<br/><br/>
<a name="example5"></a>
<a href="images/Example94film.jpg" target="_blank">
 <img src="images/Example94film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 5: [[Permalink1|http://www.imdb.com/title/tt0050083/]] [[Permalink2|http://www.imdb.com/title/tt0118528/]] The name of the film and the name of the person who wrote screenplay for film in freebase topic match with two films on IMDB. Since screenplays can be adapted for different movies with the same title, initial release year is also used in addition of the writer for the match. Hence the middle topic is a match with the Left Hand Side.

<br/><br/>
<a name="example6"></a>
<a href="images/Example90film.jpg" target="_blank">
 <img src="images/Example90film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 6: [[Permalink|http://www.imdb.com/title/tt0268978/]] The name of the films and a song written for the film match on both the sources. Hence it is a match.

<br/><br/>
<a name="example7"></a>
<a href="images/Example89film.jpg" target="_blank">
 <img src="images/Example89film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 7: [[Permalink|http://www.imdb.com/title/tt0243736/]] The name of the films and two of the production companies match on both the sources. Hence it is a match.

<br/><br/>
<a name="example8"></a>
<a href="images/Example82film.jpg" target="_blank">
 <img src="images/Example82film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 8: [[Permalink|http://www.imdb.com/title/tt0424757/]] The name of the films and the cinematographers match on both the sources. Hence it is a match.

<br/><br/>
<a name="example9"></a>

<a href="images/Example88film.jpg" target="_blank">
 <img src="images/Example88film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 8](#wiki-pattern8) Example 9: [[Permalink|http://www.imdb.com/title/tt0060665/]] The name of the films and the casting directors match on both the sources. Hence it is a match.

<br/><br/>
<a name="example10"></a>
<a href="images/Example95film.jpg" target="_blank">
 <img src="images/Example95film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 9](#wiki-pattern9) Example 10: [[Permalink|http://www.imdb.com/title/tt0039335/]] The name of the films and their producers match on both the sources. Hence it is a match.

<br/><br/>
<a name="example11"></a>
<a href="images/Example84film.jpg" target="_blank">
 <img src="images/Example84film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 10](#wiki-pattern10) Example 11: [[Permalink|http://www.imdb.com/title/tt0298203/]] The name of the films and their executive producers match on both the sources. Hence it is a match.

<br/><br/>
<a name="example12"></a>
<a href="images/Example91film.jpg" target="_blank">
 <img src="images/Example91film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 11](#wiki-pattern11) Example 12: [[Permalink|http://www.imdb.com/title/tt0117913]] The film names and some of the lead actors and actresses match on both the sources. Hence it is a match.

<br/><br/>
<a name="example13"></a>
<a href="images/Example93film.jpg" target="_blank">
 <img src="images/Example93film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 12](#wiki-pattern12) Example 13: [[Permalink|http://www.imdb.com/title/tt0080339/]] The film names and the directors match on both the sources. Hence it is a match.

<br/><br/>
<a name="example14"></a>
<a href="images/Example16.png" target="_blank">
 <img src="images/Example16.png" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 12](#wiki-pattern12) Example 14: In this example, there are 3 topics on the Right Hand Side (RHS) that have a matching name with the Left Hand Side (LHS) topic. But only the first one has a director match in addition to name match with the topic on LHS. Hence it is a match.

<br/><br/>
<a name="example15"></a>
<a href="images/Example92film.jpg" target="_blank">
 <img src="images/Example92film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 13](#wiki-pattern13) Example 15: [[Permalink|http://www.imdb.com/title/tt0086859/]] The posters of the film match on both the sources. Hence it is a match.

<br/><br/>
<a name="example16"></a>
<a href="images/Example172film.jpg" target="_blank">
 <img src="images/Example172film.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 14](#wiki-pattern14) Example 16: [[Permalink|http://www.imdb.com/title/tt0092494/]] The film titles, the initial release dates and the story writers of the film match on both the sources. Hence it is a match.

<br/><br/>
<a name="example17"></a>
<a href="images/Example164film.jpg" target="_blank">
 <img src="images/Example164film.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
Example 17: [[Permalink|http://www.goodreads.com/book/show/702539.Get_Shorty]] Here the topic titles match but Left Hand Side consists of a film topic while Right Hand Side has a book topic. Hence these incompatible topics should not be reconciled.