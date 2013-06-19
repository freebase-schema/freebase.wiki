## Person (/people/person)
***
## Type Definition 
A person is a human being (man, woman or child) known to have actually existed. Living persons, celebrities and politicians are persons, as are deceased persons. 

**Note:** A person topic is distinct from a user in Metaweb. Users have profiles that can only be edited by the users themselves. A person topic can be edited by anyone and is intended as a factual representation of details about a person.

### Things That Are Persons 

* living persons, celebrities, politicians, etc. (e.g. [[Jeff Kinney|http://www.freebase.com/view/m/0411mz6]], [[Julia Roberts|http://www.freebase.com/view/en/julia_roberts]], [[Barack Obama|http://www.freebase.com/view/en/barack_obama]])

* deceased persons and historical persons (e.g. [[Anne Frank|http://www.freebase.com/view/en/anne_frank]], [[Henry VIII of England|http://www.freebase.com/view/en/henry_viii_of_england]], [[Brittany Murphy|http://www.freebase.com/view/en/brittany_murphy]]); these should also be typed as a [[deceased person|http://www.freebase.com/type/schema/people/deceased_person]].

### Things That Are NOT Persons 

* groups of people like twins, duos, couples (e.g. [[Bob and Mike Bryan|http://www.freebase.com/view/en/bob_and_mike_bryan]], [[Wayans brothers|http://www.freebase.com/view/en/wayans_brothers]], [[Brangelina|http://www.freebase.com/view/en/brangelina]]); there is currently no Commons type to use for this kind of concept. A number of user-contributed types exist which can be used, for example [[notable couple|http://www.freebase.com/type/schema/user/narphorium/people/notable_couple]], [[people|http://www.freebase.com/type/schema/base/collectives/people]] and [[twins|http://www.freebase.com/type/schema/base/lookalikes/twins]].

* pseudonyms, stage names and pen names; these should in general be merged into the aliased topic.

* given names

 * Use the [[given name|http://www.freebase.com/view/base/givennames/given_name]] type for people's names (e.g. [[Michael|http://www.freebase.com/view/m/04mwpn9]], [[Lia|http://www.freebase.com/view/m/04n7gdb]])

* professions, ranks and titles

 * Use the [[profession|http://www.freebase.com/view/people/profession]] type for people's professions (e.g. [[nurse|http://www.freebase.com/view/en/nurse]]) 

 * Use the [[military rank|http://www.freebase.com/view/military/rank]] type for people's military ranks (e.g. [[colonel|http://www.freebase.com/view/en/colonel]]) 

 * Use the [[noble title|http://www.freebase.com/view/royalty/noble_title]] type for people's titles (e.g. [[Duke of Normandy|http://www.freebase.com/view/en/duke_of_normandy]])

* fictional characters and fictitious persons 

 * Use the [[fictional character|http://www.freebase.com/view/fictional_universe/fictional_character]] type for these.

  * fictional characters (e.g. [[Sookie Stackhouse|http://www.freebase.com/view/en/sookie_stackhouse]], [[Han Solo|http://www.freebase.com/view/en/han_solo]], [[Finn Hudson|http://www.freebase.com/view/m/09v2s_9]])

* Mythical and legendary figures (e.g. [[Santa Claus|http://www.freebase.com/view/en/santa_claus]])

 * Use the [[fictional character|http://www.freebase.com/view/fictional_universe/fictional_character]] and [[mythical person|http://www.freebase.com/view/base/folklore/mythical_person]] types for these.

* Deities or Gods

 * Use the [[deity|http://www.freebase.com/view/religion/deity]] type for these.

* the _representation_ of a real person in fiction

 * these should be given a separate topic, which is then linked to the real person by the "based on" property of the [[fictional character|http://www.freebase.com/view/fictional_universe/fictional_character]] type (which will co-type the person as a [[person or being in fiction|http://www.freebase.com/view/fictional_universe/person_in_fiction]]). See for example, [[Henry V of England|http://www.freebase.com/view/en/henry_v_of_england]] (the real person) and [[Henry V|http://www.freebase.com/view/m/02nw8cd]] (the representation of the real person in fiction).

### Edge Cases
* For some topics in Freebase, it can be difficult to tell if the person really existed or not. For example, there are a number of topics in Freebase (from Wikipedia pages) referring to ancient Chinese characters  (e.g. [[Qin Mi|http://www.freebase.com/view/en/qin_mi]], [[Chen Heng|http://www.freebase.com/view/en/chen_heng]], [[Bao Xin|http://www.freebase.com/view/en/bao_xin]]). How to type these is currently being discussed.

## Identity Criterion
* [[Person Identity Criteria|people-person-id_criteria]]
