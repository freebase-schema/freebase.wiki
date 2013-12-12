## Identity Criterion for Organization type

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the names of the organizations listed on both the sources are same or match approximately. Sometimes the names may be abbreviated. For ex. EU vs European Union or UN vs United Nations.

* ***headquarters_match***: There is a *headquarters_match* if one of the organization headquarters addresses (including city, state, and country) listed in Freebase property /organization/organization/headquarters (Headquarters) matches with ONE OF the headquarters addresses on the other source.

* ***date_founded_match***: There is a *date_founded_match* if the organization founding date listed in Freebase property /organization/organization/date_founded (Date founded) matches with the date on the other source.

* ***place_founded_match***: There is a *place_founded_match* if the organization founded place listed in Freebase property /organization/organization/place_founded (Place founded) matches with the place on the other source.

* ***founders_match***: There is a *founders_match* if at least one of the organization founders listed in Freebase property /organization/organization/founder (Founder) matches with the founders on the other source. In addition to persons (/people/person), countries (/location/country), governments (/government/government), companies (/business/company) and organizations (/organization/organization) can also be organization founders as well.

* ***board_members_match***: There is a *board_members_match* if at least one of the organization board members listed in Freebase property /organization/organization/board_members (Board members) matches with the board members on the other source.

* ***involved_in_merger_match***: There is an *involved_in_merger_match* if the organization  merger information listed in Freebase property /organization/organization/involved_in_merger  (Involved in merger) matches with the merger information on the other source.

* ***product_of_merger_match***: There is a *product_of_merger_match* if the organization has been created from a merger of organizations and merger information listed in Freebase property /organization/organization/product_of_merger (Product of merger) matches with the merger information on the other source.

* ***email_match***: There is an *email_match* if at least one of the organization emails listed in Freebase property /organization/organization/email (Email) matches with the emails on the other source.

* ***phone no_match***: There is a *phone_no_match* if at least one of the organization phone numbers listed in Freebase property /organization/organization/phone_number (Phone number) matches with the phone number on the other source.

* ***spun_off_from_match***: There is a *spun_off_from_match* if the organization has spun off from another organization and spun off information listed under Freebase property /organization/organization/spun_off_from (Spun Off from) matches with the information on the other source.

* ***spin_off_match***: There is a *spin_off_match* if at least one of the organizations that has spun off listed in Freebase property /organization/organization/spin_off (Spin Off) matches with the spun off organization on the other source.

* ***parent_match***: There is a *parent_match* if the parent organization listed in Freebase property /organization/organization/parent (Parent) matches with the parent organization on the other source.

* ***child_match***: There is a *child_match* if the child organization listed in Freebase property /organization/organization/child (Child) matches with the child organization on the other source.

* ***previous_names_match***: There is a  *previous_names_match* if at least one of the organization’s previous names listed in Freebase property /organization/organization/previous_names (Previous names) matches with the previous names on the other source.

* ***locations_match***: There is a  *locations_match* if at least one of the organization locations such as offices, stores, outlets, plants, campuses listed in Freebase property /organization/organization/organization_locations (Organization_location) matches with the organization locations on the other source.

* ***acquired_by_match***: There is an *acquired_by_match* if the organization has been acquired by another organization and the acquiring organization listed in Freebase property /organization/organization/acquired_by (Acquired_By) matches with the acquiring organization on the other source.

* ***organizations_acquired_match***: There is an *organizations_acquired_match* if at least one of the acquired organizations listed in Freebase property /organization/organization/companies_acuired (Organizations acquired) matches with the acquired organizations on the other source.

* ***leadership_match***: There is a  *leadership_match* if at least one of the organization leaders listed in Freebase property /organization/organization/leadership (Leadership) matches with the leaders on the other source.

* ***partnership_match***: There is a *partnership_match* if at least one of the organization partners listed in Freebase property /organization/organization/partnerships (Partnerships) match with the partners on the other source. 

* ***slogan_match***: There is a *slogan_match* if at least one of the company slogans listed in Freebase property /organization/organization/slogan (Slogan) match with the slogans on the other source.


### General guidelines for establishing identity between two Organizations  
Here are some typical patterns for determining identity of two Organizations:

1. <a name="pattern39.1"></a> *name_match* and *headquarters_match* . ([Example 1](#wiki-example39.1))
  
2. <a name="pattern39.2"></a> *name_match* and *date_founded_match* . ([Example 2](#wiki-example39.2))

3. <a name="pattern39.3"></a> *name_match* and *place_founded_match* . ([Example 3](#wiki-example39.3))

4. <a name="pattern39.4"></a> *name_match* and *founders_match* . ([Example 4](#wiki-example39.4))

5. <a name="pattern39.5"></a> *name_match* and *board_members_match* . ([Example 5](#wiki-example39.5))  

6. <a name="pattern39.6"></a> *name_match* and *involved_in_merger_match* . ([Example 6](#wiki-example39.6))

7. <a name="pattern39.7"></a> *name_match* and *product_of_merger_match* . 
([Example 7](#wiki-example39.7))

8. <a name="pattern39.8"></a> *name_match* and *email_match* . ([Example 8](#wiki-example39.8)) 
 
9. <a name="pattern39.9"></a> *name_match* and *phone_no_match* . ([Example 9](#wiki-example39.9))

10. <a name="pattern39.10"></a> *name_match* and *spun_off_from_match* . ([Example 10](#wiki-example39.10))

11. <a name="pattern39.11"></a> *name_match* and *spin_off_match* . ([Example 11](#wiki-example39.11))

12. <a name="pattern39.12"></a> *name_match* and *parent_match* . ([Example 12](#wiki-example39.12))

13. <a name="pattern39.13"></a> *name_match* and *child_match* . ([Example 13](#wiki-example39.13))

14. <a name="pattern39.14"></a> *name_match* and *previous_names_match* . ([Example 14](#wiki-example39.14))

15. <a name="pattern39.15"></a> *name_match* and *locations_match* . ([Example 15](#wiki-example39.15))

16. <a name="pattern39.16"></a> *name_match* and *acquired_by_match* . ([Example 16](#wiki-example39.16))

17. <a name="pattern39.17"></a> *name_match* and *acquired_match* . ([Example 17](#wiki-example39.17))

18. <a name="pattern39.18"></a> *name_match* and *leadership_match* . ([Example 18](#wiki-example39.18))

19. <a name="pattern39.19"></a> *name_match* and *partnership_match* . ([Example 19](#wiki-example39.19))

20. <a name="pattern39.20"></a> *name_match* and *slogan_match* . ([Example 20](#wiki-example39.20))


### Additional Patterns and Features


### Examples

<br/><br/>
<a name="example39.1"/>
<a href="images/Example287organization.jpg" target="_blank">
<img src="images/Example287organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern39.1) Example 1: [[Permalink|http://www.fairfieldlocal.org/school_home.aspx?schoolid=1]] Here the names of the organizations and their headquarters match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.2"/>
<a href="images/Example292organization.jpg" target="_blank">
<img src="images/Example292organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern39.2) Example 2: [[Permalink|http://www.redbox.com/timeline]] Here the names of the organizations and their founding years match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.3"/>
<a href="images/Example293organization.jpg" target="_blank">
<img src="images/Example293organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern39.3) Example 3: [[Permalink|http://www.playwrightshorizons.org/about/mission-and-history/]] Here the names of the organizations and the places they were founded match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.4"/>
<a href="images/Example289organization.jpg" target="_blank">
<img src="images/Example289organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 4](#wiki-pattern39.4) Example 4: [[Permalink|http://www.crunchbase.com/company/digg]] Here the names of the organizations and one of their founders match on both the sources. Hence the organizations are identical.

<br/><br/>
<a name="example39.5"/>
<a href="images/Example288organization.jpg" target="_blank">
<img src="images/Example288organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 5](#wiki-pattern39.5) Example 5: [[Permalink|http://www.reuters.com/finance/stocks/companyOfficers?symbol=DFS]] Here the names of the organizations and several of their board members match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.6"/>
<a href="images/Example312organization.jpg" target="_blank">
<img src="images/Example312organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 6](#wiki-pattern39.6) Example 6: [[Permalink|http://tviv.org/Discovery_Health]] Here the names of the organizations and the new organizations after the merge match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.7"/>
<a href="images/Example303organization.jpg" target="_blank">
<img src="images/Example303organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 7](#wiki-pattern39.7) Example 7: [[Permalink|http://www.vikingline.com/en/Investors-and-the-Group/History/Viking-Line/]] Here the names of the organizations and the organizations that were merged match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.8"/>
<a href="images/Example285organization.jpg" target="_blank">
<img src="images/Example285organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 8](#wiki-pattern39.8) Example 8: [[Permalink|http://www.forth.gr/index_main.php?c=13&l=e]] Here the names of the organizations and one of their emails match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.9"/>
<a href="images/Example286organization.jpg" target="_blank">
<img src="images/Example286organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 9](#wiki-pattern39.9) Example 9: [[Permalink|http://www.fairmont.com/seattle/]] Here the names of the organizations and their phone numbers match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.10"/>
<a href="images/Example297organization.jpg" target="_blank">
<img src="images/Example297organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 10](#wiki-pattern39.10) Example 10: [[Permalink|http://biz.yahoo.com/ic/106/106184.html]] Here the names of the organizations and the organizations they have spun off from match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.11"/>
<a href="images/Example296organization.jpg" target="_blank">
<img src="images/Example296organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 11](#wiki-pattern39.11) Example 11: [[Permalink|http://www.imec.be/ScientificReport/SR2009/HTML/1213529.html]] Here the names of the organizations and one of their spin-offs match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.12"/>
<a href="images/Example301organization.jpg" target="_blank">
<img src="images/Example301organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 12](#wiki-pattern39.12) Example 12: [[Permalink|http://www.insideview.com/directory/fujitsu-ten-limited]] Here the names of the organizations and their parent companies match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.13"/>
<a href="images/Example300organization.jpg" target="_blank">
<img src="images/Example300organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 13](#wiki-pattern39.13) Example 13: [[Permalink|http://www.wesfarmers.com.au/about-us/company-structure.html]] Here the names of the organizations and several of their children organizations match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.14"/>
<a href="images/Example290organization.jpg" target="_blank">
<img src="images/Example290organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 14](#wiki-pattern39.14) Example 14: [[Permalink|http://about.umhb.edu/our-history]] Here the names of the organizations and few of their previous names match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.15"/>
<a href="images/Example291organization.jpg" target="_blank">
<img src="images/Example291organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 15](#wiki-pattern39.15) Example 15: [[Permalink|http://www.houseofblues.com/venues/]] Here the names of the organizations and few of their venues match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.16"/>
<a href="images/Example304organization.jpg" target="_blank">
<img src="images/Example304organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 16](#wiki-pattern39.16) Example 16: [[Permalink|http://www.randomhouse.com/]] Here the names of the organizations and the organizations they were acquired by match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.17"/>
<a href="images/Example305organization.jpg" target="_blank">
<img src="images/Example305organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 17](#wiki-pattern39.17) Example 17: [[Permalink|http://www.radio-one.com/about-us/]] Here the names of the organizations and the organizations they acquired match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.18"/>
<a href="images/Example294organization.jpg" target="_blank">
<img src="images/Example294organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 18](#wiki-pattern39.18) Example 18: [[Permalink|http://www.insideview.com/directory/hamilton-beach-brands-inc]] Here the names of the organizations and one of their leaders match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.19"/>
<a href="images/Example298organization.jpg" target="_blank">
<img src="images/Example298organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 19](#wiki-pattern39.19) Example 19: [[Permalink|http://www.crownpartners.com/about]] Here the names of the organizations and some of their partners match on both the sources. Hence the organizations are identical.

<br/><br/>

<a name="example39.20"/>
<a href="images/Example299organization.jpg" target="_blank">
<img src="images/Example299organization.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 20](#wiki-pattern39.20) Example 20: [[Permalink|http://www.commonground.org/]] Here the names of the organizations and their slogans match on both the sources. Hence the organizations are identical.