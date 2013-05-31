[http://www.freebase.com/type/schema/people/person Person type at Freebase.com]

== Type Definition ==
A person is a human being (man, woman or child) known to have actually existed. Living persons, celebrities and politicians are persons, as are deceased persons. 

Note: A person topic is distinct from a user in Metaweb. Users have profiles that can only be edited by the users themselves. A person topic can be edited by anyone and is intended as a factual representation of details about a person.

=== Things That Are Persons ===

* living persons, celebrities, politicians, etc. (e.g. [http://www.freebase.com/view/m/0411mz6 Jeff Kinney], [http://www.freebase.com/view/en/julia_roberts Julia Roberts], [http://www.freebase.com/view/en/barack_obama Barack Obama])

* deceased persons and historical persons (e.g. [http://www.freebase.com/view/en/anne_frank Anne Frank], [http://www.freebase.com/view/en/henry_viii_of_england Henry VIII of England], [http://www.freebase.com/view/en/brittany_murphy Brittany Murphy]); these should also be typed as a [http://www.freebase.com/type/schema/people/deceased_person deceased person].

=== Things That Are NOT Persons ===  

* groups of people like twins, duos, couples (e.g. [http://www.freebase.com/view/en/bob_and_mike_bryan Bob and Mike Bryan], [http://www.freebase.com/view/en/wayans_brothers Wayans brothers], [http://www.freebase.com/view/en/brangelina Brangelina]); there is currently no Commons type to use for this kind of concept. A number of user-contributed types exist which can be used, for example [http://www.freebase.com/type/schema/user/narphorium/people/notable_couple notable couple], [http://www.freebase.com/type/schema/base/collectives/people people] and [http://www.freebase.com/type/schema/base/lookalikes/twins twins].

* pseudonyms, stage names and pen names; these should in general be merged into the aliased topic.

* given names
** Use the [http://www.freebase.com/view/base/givennames/given_name given name] type for people's names (e.g. [http://www.freebase.com/view/m/04mwpn9 Michael], [http://www.freebase.com/view/m/04n7gdb Lia])

* professions, ranks and titles
** Use the [http://www.freebase.com/view/people/profession profession] type for people's professions (e.g. [http://www.freebase.com/view/en/nurse nurse]) 
** Use the [http://www.freebase.com/view/military/rank military rank] type for people's military ranks (e.g. [http://www.freebase.com/view/en/colonel colonel]) 
** Use the [http://www.freebase.com/view/royalty/noble_title noble title] type for people's titles (e.g. [http://www.freebase.com/view/en/duke_of_normandy Duke of Normandy])

* fictional characters and fictitious persons 
** Use the [http://www.freebase.com/view/fictional_universe/fictional_character fictional character] type for these.
*** fictional characters (e.g. [http://www.freebase.com/view/en/sookie_stackhouse Sookie Stackhouse], [http://www.freebase.com/view/en/han_solo Han Solo], [http://www.freebase.com/view/m/09v2s_9 Finn Hudson])

* Mythical and legendary figures (e.g. [http://www.freebase.com/view/en/santa_claus Santa Claus])
** Use the [http://www.freebase.com/view/fictional_universe/fictional_character fictional character] and [http://www.freebase.com/view/base/folklore/mythical_person mythical person] types for these.

* Deities or Gods
** Use the [http://www.freebase.com/view/religion/deity deity] type for these.

* the ''representation'' of a real person in fiction
** these should be given a separate topic, which is then linked to the real person by the "based on" property of the [http://www.freebase.com/view/fictional_universe/fictional_character fictional character] type (which will co-type the person as a [http://www.freebase.com/view/fictional_universe/person_in_fiction person or being in fiction]). See for example, [http://www.freebase.com/view/en/henry_v_of_england Henry V of England] (the real person) and [http://www.freebase.com/view/m/02nw8cd Henry V] (the representation of the real person in fiction).

==== Edge Cases ====
* For some topics in Freebase, it can be difficult to tell if the person really existed or not. For example, there are a number of topics in Freebase (from Wikipedia pages) referring to ancient Chinese characters  (e.g. [http://www.freebase.com/view/en/qin_mi Qin Mi], [http://www.freebase.com/view/en/chen_heng Chen Heng], [http://www.freebase.com/view/en/bao_xin Bao Xin]). How to type these is currently being discussed.

