# Identity criterion for types
## Gollum Goal
The goal of the Identity Criteria project is to document identity for various types in Freebase by establishing a common, easily accessible framework for reconciliation and merges involving various Freebase types. For this purpose we are formulating a set of recommendations for defining identity for each freebase type. These recommendations consist of features used for determining identity (i.e., various property matches), patterns of features to look for, and relevant examples.

With the identity defined for the semantic types anyone doing reconciliation of external topics to Freebase and merges of topics within Freebase can use this information on identity. This gives an alternative to people who otherwise have to make up the logic every time they do a reconciliation project or an individual merge. These suggestions for identity are meant to be used by humans, as well as by any application implementing a machine-based reconciliation algorithm.

We intend for these descriptions of identity to be improving over time, based on community feedback. For any changes please make edits directly to the identity guidelines on the wiki page for the concerned type, listed in the table below.


| S No.        | Type           | Link to Identity Criteria  |
| ------------- |:-------------:|:-----:|
| 1. | /location/location | [[Location identity criteria|location-location-id_criteria]] |
| 2. | /people/person     |  [[Person identity criteria|people-person-id_criteria]]   |
| 3. |  /film/film    |   [[Film identity criteria|film-film-id_criteria]]  |
| 4. |  /film/director    |  [[Film Director identity criteria|film-director-id_criteria]]  |
| 5. |   /book/book   |  [[Book identity criteria|book-book-id_criteria]]  |
| 6. |  /tv/tv_actor    |  [[TV Actor identity criteria|tv-tv_actor-id_criteria]]  |
| 7. |  /film/actor    |   [[Film Actor identity criteria|film-actor-id_criteria]]  |
| 8. |  /book/author    |  [[Author identity criteria|book-author-id_criteria]]   |
| 9. |   /sports/sports_team   |  [[Sports Team identity criteria|sports-sports_team-id_criteria]]   |
| 10. |  /film/producer   |  [[Film Producer identity criteria|film-producer-id_criteria]]   |
| 11. |   /film/writer   |  [[Film Writer identity criteria|film-writer-id_criteria]]  |
| 12. |  /location/country    |  [[Country identity criteria|location-country-id_criteria]]   |
| 13. |  /sports/pro_athlete    |  [[Athlete identity criteria|sports-pro_athlete-id_criteria]]  |
| 14. | /music/producer | [[Record Producer identity criteria|music-producer-id_criteria]]  |
| 15. | /architecture/structure | [[Architecture Structure identity criteria|architecture-structure-id_criteria]]  |
| 16. | /music/composer| [[Composer identity criteria|music-composer-id_criteria]]  |
| 17. | /architecture/building | [[Building identity criteria|architecture-building-id_criteria]]  |
| 18. | /music/composition | [[Composition identity criteria|music-composition-id_criteria]]  |
| 19. | /music/lyricist | [[Lyricist identity criteria|music-lyricist-id_criteria]]  |
| 20. | /travel/tourist_attraction | [[Tourist Attraction identity criteria|travel-tourist_attraction-id_criteria]]  |
| 21. | /architecture/museum | [[Museum identity criteria|[[Museum identity criteria|architecture-museum-id_criteria]]  |
| 22. | /geography/geographical_feature | [[Geographical Feature identity criteria|geography-geographical_feature-id_criteria]]  |
| 23. | /tv/tv_program | In Progress  |
| 24. | /chemistry/chemical_compound | In Progress  |
| 25. | /music/album | In Progress  |
| 26. | /government/politician | In Progress  |
| 27. | /american_football/football_team | [[American Football Team identity criteria|american_football-football_team-id_criteria]]  |
| 28. | /soccer/football_team | In Progress  |
| 29. | /american_football/football_player | [[American Football Player identity criteria|american_football-football_player-id_criteria]]  |
| 30. | /visual_art/visual_artist | In Progress  |
| 31. | /soccer/football_player | In Progress  |
| 32. | /geography/body_of_water | In Progress  |
| 33. | /olympics/olympic_athlete | In Progress  |
| 34. | /amusement_parks/park |  In Progress |
| 35. | /biology/animal_breed | In Progress  |
| 36. | /theater/theater_actor | In Progress  |
| 37. | /film/film_series| In Progress  |
| 38. | /music/musical_group | In Progress  |
| 39. | /music/artist| In Progress  |
| 40. | /music/group_member| In Progress  |
| 41. | /biology/organism_classification | In Progress  |
| 42. | /education/university|  In Progress |
| 43. | /education/school| In Progress  |
| 44. | /location/us_state|  In Progress |
| 45. | /geography/island| In Progress  |
| 46. | /location/us_county|  In Progress |
| 47. | /music/musical_release|  In Progress |
| 48. | |   |
| 49. | |   |