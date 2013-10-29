## Identity Criterion for Structure type

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the structures or their aliases listed on both the sources match. Sometimes structure names may match approximately, may be localized or may be abbreviated on the sources.

* ***opened_date_match***: There is an *opened_date_match* if the construction completion or the structure opened date (year should be enough) listed in Freebase property /architecture/structure/opened (Opened) matches with the date on the other source.

* ***closed_date_match***: There is a *closed_date_match* if the structure closed or shut down date (year should be enough) listed in Freebase property /architecture/structure/closed (Closed) matches with the date on the other source.

* ***owner_match***: There is an *owner_match* if at least one of the structure owners listed in Freebase property /architecture/structure/owner (Owner) matches with the structure owners on the other source.

* ***destruction_date_match***: There is a *destruction_date_match* if the structure destruction date (Year should be enough) listed in Freebase property /architecture/structure/destruction_date (Destruction Date) matches with the destruction date on the other source.

* ***architect_match***: There is an *architect_match* if at least one of the structure architects listed in Freebase property /architecture/structure/architect (Architect) matches with the architects on the other source.

* ***architecture_firm_match***: There is an *architecture_firm_match* if at least one of the structure architecture firms listed in Freebase property /architecture/structure/architecture_firm (Architecture Firm) matches with the architecture firms on the other source.


### General guidelines for establishing identity between two Structures
Here are some typical patterns for determining identity of two structures:

1. <a name="pattern1"></a> *name_match* and *opened_date_match*. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> *name_match* and *closed_date_match*. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> *name_match* and *owner_match*. ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> *name_match* and *destruction_date_match*. ([Example 4](#wiki-example4))
1. <a name="pattern5"></a> *name_match* and *architect_match*. ([Example 5](#wiki-example5))
1. <a name="pattern6"></a> *name_match* and *architecture_firm_match*. ([Example 6](#wiki-example6))




### Additional Patterns and Features
[[Identity features, patterns and examples|location-location-id_criteria]] for [[/location/location/|http://www.freebase.com/location/location]] type are also applicable for establishing identity relationships in type [[/architecture/structure|http://www.freebase.com/architecture/structure]].


### Examples

<br/><br/>
<a name="example1"></a>
<a href="images/Example153structure.jpg" target="_blank">
 <img src="images/Example153structure.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|http://www.royalalberthall.com/about/default.aspx]] Here the names of the structures and their opening dates match on both the sources. Hence the structures are identical.

<br/><br/>
<a name="example2"></a>
<a href="images/Example152structure.jpg" target="_blank">
 <img src="images/Example152structure.jpg" border="1" height="400" width="625">
</a>


<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|http://www.chicagoarchitecture.info/Building/3168/The-Home-Insurance-Building.php]] Here the names of the structures and their closing dates match on both the sources. Hence it is a match.

<br/><br/>
<a name="example3"></a>
<a href="images/Example154structure.jpg" target="_blank">
 <img src="images/Example154structure.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.ueharlax.ac.uk/harlaxton/history/BriefHistory.cfm]] Here the names of the structures and their owners match. Hence the structures are identical.

<br/><br/>
<a name="example4"></a>
<a href="images/Example178structure.jpg" target="_blank">
 <img src="images/Example178structure.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4:[[Permalink|http://www.hvtesla.com/fonthill/]] Here the names of the structures and their destruction dates (years) match. Hence the structures are identical.

<br/><br/>
<a name="example5"></a>
<a href="images/Example193structure.jpg" target="_blank">
 <img src="images/Example193structure.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 5: [[Permalink|http://www.nationaltrust.org.uk/cragside/history/]] Here the names of the structures and their architects match on both the sources. Hence the structures are identical.

<br/><br/>
<a name="example6"></a>
<a href="images/Example194structure.jpg" target="_blank">
 <img src="images/Example194structure.jpg" border="1" height="400" width="625">
</a>

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 6: [[Permalink|http://www.aviewoncities.com/nyc/grandcentralterminal.htm]] Here the names of the structures and one of their architecture firms match on both the sources. Hence the structures are identical.