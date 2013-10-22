## Identity Criterion for Author type


### Features for establishing identity __relationships__
* ***name_match***: There is a *name_match* if the names of the book authors or aliases on both the sources are same or match approximately. Sometimes author names may have initials, prefix, maiden names, nick names. These should be taken into consideration.

* ***works_written_match***: There is a *works_written_match* if at least one of the written literary works listed in Freebase property /book/author/works_written (Works written) matches with the written works on the other source.

* ***works_edited_match***: There is a *works_edited_match* if at least one of the edited literary works listed in Freebase property /book/author/works_edited (Works edited) matches with the edited works on the other source.

* ***series_written_match***: There is a *series_written_match* if at least one of the written or contributed by literary work series listed in Freebase property /book/author/series_written_or_contributed_to (Series Written (or Contributed To))  matches with the series on the other source.

* ***contributing_author_match***: There is a *contributing_author_match* if at least one of the author’s contribution work listed in Freebase property /book/author/contributing_author_match (Contributing author to)  matches with the contributing works on the other source.

* ***awards_match***: There is an *awards_match* if at least one of the nominations or awards (country/association, category and year) received by the author listed in Freebase topic matches with the nominations or awards on the other source.


## General guidelines for establishing identity between two Authors
Here are some typical patterns for determining identity of two book authors:

1. <a name="pattern1"></a> *name_match* and *works_written_match*. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *works_edited_match*. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> *name_match* and *series_written_match*. ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> *name_match* and *contributing_author_match*. ([Example 4](#wiki-example4))
1. <a name="pattern5"></a> *name_match* and *awards_match*.  ([Example 5](#wiki-example5))



## Additional patterns and features
[[Identity features, patterns and examples|people-person-id_criteria]] for [[/people/person/|http://www.freebase.com/people/person]] type are also applicable for establishing identity relationships in type [[/book/author|http://www.freebase.com/book/author]].


### Examples

<br/><br/>
<a name="example1"></a> 
<a href="images/Example138bookauthor.jpg" target="_blank">
 <img src="images/Example138bookauthor.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.isfdb.org/cgi-bin/ea.cgi?Gene_Wolfe]] Here the names of the authors and several of their written works match on both the sources. Hence the authors are identical.

<br/><br/>
<a name="example2"></a> 
<a href="images/Example139bookauthor.jpg" target="_blank">
 <img src="images/Example139bookauthor.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.ericflint.net/index.php/bibliography/]] Here the names of the authors and one of the books edited by them match on both the sources. Hence the book authors are identical.

<br/><br/>
<a name="example3"></a>
<a href="images/Example137bookauthor.jpg" target="_blank">
 <img src="images/Example137bookauthor.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalik|http://www.michaelcross.me.uk/isfdb/ShowAuthor.php?selected_author=Frederik+Pohl]] Here the names of the authors and some of the series written by them match on both the sources. Hence the book authors are identical.

<br/><br/>
<a name="example4"></a> 
<a href="images/Example179author.jpg" target="_blank">
 <img src="images/Example179author.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4:[[Permalink|http://www.michaelswanwick.com/nonfic/biblio.html]] Here the names of the authors and one of the books/story collection they have contributed to match on both the sources. Hence the book authors are identical.

<br/><br/>
<a name="example5"></a> 
<a href="images/Example140bookauthor.jpg" target="_blank">
 <img src="images/Example140bookauthor.jpg" border="1" height="400" width="625">
</a>



<br/><br/>
[Pattern 5](#wiki-pattern5) Example 5: [[Permalink|http://www.tracykidder.com/about.php]] In this example the names of the authors and several of the awards received by them match on both the sources. Hence it is a match.