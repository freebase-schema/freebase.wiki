## Identity Criterion for Country type
The general information on the Identity Criterion for various freebase types is given at [[identity criteria for types|Identity_criterion_for_types]]. If anyone in the community want any changes to be done to the identity criterion for [[/location/country|http://www.freebase.com/location/country]], please make edits directly to the features and guidelines below.


### Features for establishing identity relationships
* _**name_match**_ : There is a _name_match_ if the names of the countries listed on both the sources match. Sometimes names may match approximately due to abbreviations or empirical names. For ex. USA vs United States of America or Holland vs Netherlands.

* _**capital_name_match**_: There is a _capital_name_match_ if the country capital listed in Freebase property /location/us_state/capital (Capital) matches with the capital on the other source.

* _**date_founded_match**_: There is a _date_founded_match_, if the country founded date (year is enough) listed in Freebase property /location/dated_location/date_founded (Date founded) is same as the date on the other source.

* _**date_dissolved_match**_: There is a _date_dissolved_match_ if the country dissolved date (year is enough) listed in Freebase property /location/date_location/date_dissolved (Date dissolved) is same as the date on the other source.

* _**calling_code_match**_: There is a _calling_code_match_ if the country calling code listed in Freebase property /location/country/calling_code (Calling code) matches with the calling code on the other source.

* _**ISO_short_name_match**_: There is an _ISO_short_name_match_, if the country ISO shortname listed in Freebase property /location/country/iso3166_1_shortname (ISO Short Name) matches with the ISO shortname on the other source.

* _**FIPS_code_match**_: There is a _FIPS_code_match_, if the country FIPS code listed in Freebase property /location/country/fips10_4 (FIPS Code) is same as the FIPS code on the other source.

* _**ISO_numeric_match**_: There is an _ISO_numeric_match_ if the country ISO Numeric code listed in Freebase property /location/country/iso_numeric (ISO Numeric) matches with the ISO numeric code on the other source.

* _**ISO_alpha2_match**_: There is an _ISO_alpha2_match_ if the country ISO Alpha 2 code listed in Freebase property /location/country/iso3166_1_alpha2 (ISO Alpha 2) matches with the ISO alpha 2 code on the other source.

* _**ISO_alpha3_match**_: There is an _ISO_alpha3_match_ if the country ISO Alpha 3 code listed in Freebase property /location/country/iso_alpha_3 (ISO Alpha 3) matches with the ISO alpha 3 code on the other source.


### General guidelines for establishing identity between two Countries
Here are some typical patterns for determining identity of two countries:

1. <a name="pattern1"></a> name_match and capital_name_match. ([Example 1](#wiki-example1))
1. <a name="pattern2"></a> name_match and date_founded_match. ([Example 2](#wiki-example2))
1. <a name="pattern3"></a> name_match and date_dissolved_match. ([Example 3](#wiki-example3))
1. <a name="pattern4"></a> name_match and calling_code_match. ([Example 4](#wiki-example4))
1. <a name="pattern5"></a> name_match and FIPS_code_match. ([Example 5](#wiki-example5))
1. <a name="pattern6"></a> name_match and ISO_short_name_match. ([Example 6](#wiki-example6))
1. <a name="pattern7"></a> name_match and ISO_alpha3_match. ([Example 7](#wiki-example7))
1. <a name="pattern8"></a> name_match and ISO_alpha2_match. ([Example 8](#wiki-example8))
1. <a name="pattern9"></a> name_match and ISO_numeric_match. ([Example 9](#wiki-example9))


### Additional Patterns and Features
[[Identity features, patterns and examples|location-location-id_criteria]] for [[/location/location/|http://www.freebase.com/location/location]] type are also applicable for establishing identity relationships in type [[/location/country|http://www.freebase.com/location/country]].


### Examples

<br/><br/>
<a name="example1"></a>
[[/images/Example31.png|frame|align=center]]

<br/><br/>
[Pattern 1](#wiki-pattern1) Example 1: [[Permalink|https://www.cia.gov/library/publications/the-world-factbook/geos/er.html]] Here the names of the countries and their capitals match on both the sources. Hence it is a match.

<br/><br/>
<a name="example2"></a>
[[/images/Example159country.jpg|frame|align=center]]

<br/><br/>
[Pattern 2](#wiki-pattern2) Example 2: [[Permalink|https://www.cia.gov/library/publications/the-world-factbook/geos/ck.html]] Here the names of the countries and their founded date match on both the sources. Hence the countries are identical.

<br/><br/>
<a name="example3"></a>
[[/images/Example158country.jpg|frame|align=center]]

<br/><br/>
[Pattern 3](#wiki-pattern3) Example 3: [[Permalink|http://www.worldatlas.com/webimage/countrys/namerica/caribb/an.htm]] Here the names of the countries and their dissolved dates match on both the sources. Hence the countries are identical.

<br/><br/>
<a name="example4"></a>
[[/images/Example157country.jpg|frame|align=center]]

<br/><br/>
[Pattern 4](#wiki-pattern4) Example 4: [[Permalink|http://www.allcountries.eu/lesotho.htm]] Here the names of the countries and their calling codes match on both the sources. Hence it is a match.

<br/><br/>
<a name="example5"></a>
[[/images/Example156country.jpg|frame|align=center]]

<br/><br/>
[Pattern 5](#wiki-pattern5) Example 5: [[Permalink|http://www.statoids.com/uck.html]] Here the names of the countries and their FIPS code match on both the sources. Hence it is a match.

<br/><br/>
<a name="example6"></a>
[[/images/Example160country.jpg|frame|align=center]]

<br/><br/>
[Pattern 6](#wiki-pattern6) Example 6: [[Permalink|http://en.wikipedia.org/wiki/Republic_of_Macedonia]] Here the names of the countries and their ISO Short Names match on both the sources. Hence the countries are identical.

<br/><br/>
<a name="example7"></a>
[[/images/Example182country.jpg|frame|align=center]]

<br/><br/>
[Pattern 7](#wiki-pattern7) Example 7: [[Permalink|http://www.fao.org/countryprofiles/index/en/?iso3=AND]] Here the names of the countries and their ISO Alpha 3 codes match on both the sources. Hence the countries are identical.

<br/><br/>
<a name="example8"></a>
[[/images/Example181country.jpg|frame|align=center]]

<br/><br/>
[Pattern 8](#wiki-pattern8) Example 8: [[Permalink|http://www.nationsonline.org/oneworld/montenegro.htm]] Here the names of the countries and their ISO Alpha 2 codes match on both the sources. Hence the countries are identical.

<br/><br/>
<a name="example9"></a>
[[/images/Example180country.jpg|frame|align=center]]

<br/><br/>
[Pattern 9](#wiki-pattern9) Example 9: [[Permalink|http://www.geognos.com/geo/en/cc/md.html]] Here the names of the countries and their ISO Numeric codes match on both the sources. Hence the countries are identical.