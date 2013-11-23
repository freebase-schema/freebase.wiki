## Identity Criterion for Business Operation type

### Features for establishing identity relationships

* ***name_match***: There is a *name_match* if the business operation names or aliases match on both the sources. Sometimes the names may be abbreviated such as PWC vs PricewaterhouseCoopers. Business operation names may also vary by including or excluding things like "Inc." or "Incorporaterd" or "Gmbh". Their names can also be changed over time such as Andersen Consulting vs Accenture.

* ***major_customer_match***: There is a *major_customer_match* if at least one of the big customers of the business operation listed in Freebase property /business/business_operation/major_customer (Major customer) matches with the customers on the other  source.

* ***industry_match***: There is an *industry_match* if the industry that the business operation operates in listed in Freebase property /business/business_operation/industry (Industry) matches with the industries on the other source.

* ***competitive_space_match***: There is a *competitive_space_match* if the business operation has brands and products in a competitive space listed in Freebase property /business/business_operation/competitive_space (Competitive space) and it matches with the competitive space on the other source.


### General guidelines for establishing identity between two Business Operations
Here are some typical patterns for determining identity of two Business Operations:

1. <a name="pattern38.1"></a> *name_match* and *major_customer_match*
([Example 1](#wiki-example38.1))

2. <a name="pattern38.2"></a> *name_match* and *industry_match*
([Example 2](#wiki-example38.2))

3. <a name="pattern38.3"></a> *name_match* and *competitive_space_match* ([Example 3](#wiki-example38.3))

### Additional Patterns and Features
[[Identity features, patterns and examples|organization-organization-id_criteria]] for [[/organization/organization|http://www.freebase.com/organization/organization]] type are also applicable for establishing identity in type [[/business/business_operation|http://www.freebase.com/business/business_operation]].


### Examples

<br/><br/>
<a name="example38.1"/>
<a href="images/Example276busoperation.jpg" target="_blank">
<img src="images/Example276busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 1](#wiki-pattern38.1) Example 1: [[Permalink|http://www.mondeca.com/Clients]] Here the names of the business operations and their major customers match on both the sources. Hence the business operations are identical.


<br/><br/>
<a name="example38.2"/>
<a href="images/Example277busoperation.jpg" target="_blank">
<img src="images/Example277busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 2](#wiki-pattern38.2) Example 2: [[Permalink|https://www.ubisoftgroup.com/en-us/about_ubisoft/world_presence/studio_toronto.aspx]] Here the names of the business operations and their industries match on both the sources. Hence the business operations are identical.

<br/><br/>
<a name="example38.3"/>
<a href="images/Example278busoperation.jpg" target="_blank">
<img src="images/Example278busoperation.jpg" border="1" height="400" width="625">
</a>

<br/><br/>

[Pattern 3](#wiki-pattern38.3) Example 3: [[Permalink|http://www.npsp.com/]] Here the names of the business operations and their competitive spaces match on both the sources. Hence the business operations are identical.