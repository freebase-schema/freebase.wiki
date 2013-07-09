## Identity Criterion for Book type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/book/book|http://www.freebase.com/book/book]], please make edits directly to the features and guidelines below.

### Features for establishing identity relationships

* **title_match**: There is a _title_match_ if the titles of the books on both the sources are same or match approximately.

* _**author_match**_: There is an _author_match_ if at least one of the book authors listed under Freebase property /book/written_work/author (Author) matches with the authors on the other source.
* _**editions_match**_: There is an _editions_match_  if at least one of the book editions (with edition title, year, publisher) listed under freebase property /book/book/editions (Editions) or /book/book/first_edition (First edition) matches with the editions on the other source.

* _**first_publication_date_match**_: There is a _first_publication_date_match_ if the date (to the day level) that the book was first published in any form (i.e., hardcover, softcover, e-book) listed under freebase property /book/written_work/date_of_first_publication (Date of first publication) is same as the date on the other source. Sometimes only the year of publication may be available and if it matches on both sources, it is a match.

* _**part_of_series_match**_: There is a _part_of_series_match_ if this book is part of a series and the series listed under the Freebase property /book/written_work/part_of_series (Part of series) matches with the series on the other source.

* _**cover_page_match**_:There is a _cover_page_match_ if the illustrated cover page of the book on freebase topic is same as the cover page illustration on the other source.

* _**awards_match**_: There is an _awards_match_ if at least one of the nominations or awards (country/association, category and year) received by the book matches with the nominations or awards on the other source.   

### General guidelines for establishing identity between two Books
Books should not be matched to other incompatible types such as book edition, TV program, or film ([Example 8](#wiki-example8)).

Here are some typical patterns for determining identity of two books:

1. <a name="pattern1"/> _title_match_ and _author_match_ ([Example 1](#wiki-example1))
1. <a name="pattern2"/> _title_match_ and _first_publication_date_match_ ([Example 2](#wiki-example2))
1. <a name="pattern3"/> _title_match_ and _part_of_series_match_ ([Example 3](#wiki-example3))
1. <a name="pattern4"/> _title_match_ and _editions_match_ ([Example 4](#wiki-example4) , [Example 5](#wiki-example5))
1. <a name="pattern5"/> _title_match_ and _awards_match_ ([Example 6](#wiki-example6))
1. <a name="pattern6"/> _title_match_ and _cover_page_match_ ([Example 7](#wiki-example7))


### Examples 

<br/><br/>
<a name="example1"/>
<a href="images/Example106book.jpg" target="_blank">
 <img src="images/Example106book.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://en.wikipedia.org/wiki/The_Diamond_Age]] Here the title of the books and their authors match on both the sources. Hence the books are identical.


<br/><br/>
<a name="example2"/>
<a href="images/Example109book.jpg" target="_blank">
 <img src="images/Example109book.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://en.wikipedia.org/wiki/Surely_You%27re_Joking,_Mr._Feynman!]] In this example the title of the books and the full date of their first release match on both the sources. Hence the books are identical.

<br/><br/>
<a name="example3"/>
<a href="images/Example110book.jpg" target="_blank">
 <img src="images/Example110book.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://en.wikipedia.org/wiki/The_Clue_in_the_Crumbling_Wall]] Here the title of the books match. Also the name of the series that the book is a part of, match. Hence the books are identical.

<br/><br/>
<a name="example4"/>
<a href="images/Example174book.jpg" target="_blank">
 <img src="images/Example174book.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://en.wikipedia.org/wiki/The_Caves_of_Steel]] The title of the books and details about one of the editions (Published Year, Publisher) of the book match on both the sources. Hence the books are identical.

<br/><br/>
<a name="example5"/>
<a href="images/Example175book.jpg" target="_blank">
 <img src="images/Example175book.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 4](#wiki-pattern4) Example 5:
[[Permalink|http://biblioride.com/cronin_justin-the_passage.html]]
The title of the books and the information about first edition of the book (first edition title, publishing year, and publisher) from Left Hand Side match with the information on Right Hand Side. Hence the books are identical.

<br/><br/>
<a name="example6"/>
<a href="images/Example112book.jpg" target="_blank">
 <img src="images/Example112book.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 6:  [[Permalink|http://en.wikipedia.org/wiki/The_English_Patient]] The title of the books and the awards received by the books match on both the sources. Hence the books are identical.

<br/><br/>
<a name="example7"/>
<a href="images/Example173book.jpg" target="_blank">
 <img src="images/Example173book.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 7: [[Permalink|http://www.kk.org/outofcontrol/]] The title of the books and their cover pages are an exact match. Hence the books are identical.

<br/><br/>
<a name="example8"/>
<a href="images/Example115book.jpg" target="_blank">
 <img src="images/Example115book.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
Example 8:
[[Permalink|http://www.goodreads.com/book/show/41810.The_Robots_of_Dawn]] Here the topic titles match on both the sources, but while the freebase topic on Left Hand Side is about the book, the Right Hand Side talks about a particular edition of the book published in 2009 (the first edition being published in 1983). Hence these two topics should not be reconciled.

<br/><br/>