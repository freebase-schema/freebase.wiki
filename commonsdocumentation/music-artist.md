## Artist (/music/artist)
***
## Type definition

A [[Musical Artist|http://www.freebase.com/type/schema/music/artist]] can describe either an individual musician or a band of musicians. Typically, a Musical Artist will have released or performed on a [[Musical Album|http://www.freebase.com/type/schema/music/album]], recorded or performed on a [[Musical Track|http://www.freebase.com/type/schema/music/track]], or gone on a [[Concert Tour|http://www.freebase.com/type/schema/music/concert_tour]]. Composers and lyricists should only have this type if they are also performing or recording artists.

Individual Musical Artists can also be typed as [[Musicians|http://www.freebase.com/type/schema/music/musician]] to capture information about instruments played, group membership, and the like.

### Things that are Musical artists

* Individual music artists that perform as solo acts such as singers, guitarists, saxophonists, etc. (e.g. [[Alicia Keys|http://www.freebase.com/view/en/alicia_keys]], [[Carlos Santana|http://www.freebase.com/view/en/carlos_santana]], [[Rudy Weidoeft|http://www.freebase.com/view/en/rudy_weidoeft]]).

* Musical groups or band of musicians (e.g.  [[The Medallions|http://www.freebase.com/view/en/the_medallions]], [[D12|http://www.freebase.com/view/en/d12]], [[Brown University Band|http://www.freebase.com/view/en/brown_university_band]], [[Brooklyn Tabernacle Choir|http://www.freebase.com/view/en/brooklyn_tabernacle_choir]] ).

* Individual musicians and groups that don't have any released musical albums but have regularly performed in front of an audience such as in music festivals, concerts and tours (e.g. [[Cormac McCarthy|http://www.freebase.com/view/m/08y_mk]], [[Mariachi Rosas Divinas|http://www.freebase.com/view/en/mariachi_rosas_divinas]]).

* Musical projects (e.g. [[Era|http://www.freebase.com/view/m/01krpvl]], [[Pain|http://www.freebase.com/view/m/0bfcgc]])

### Things that are NOT musical artists

* Any person who can just sing or play musical instruments but has not released any musical albums/tracks and do not regularly perform on concerts would not be considered a musical artist. A good example of this would be [[Bill Clinton|http://www.freebase.com/view/en/bill_clinton#music]], a former U.S. president and a saxophone player.

* Supporting musicians and members of professional musical groups are not musical artists  (e.g. [[Adam Clayton|http://www.freebase.com/view/en/adam_clayton]], [[Adrian Young|http://www.freebase.com/view/en/adrian_young]]) unless they have launched their own solo careers.

 * Use the [[musician|http://www.freebase.com/view/music/group_member]] type for these.

* Classical composers and librettists (e.g. [[Franz Schubert|http://www.freebase.com/view/en/franz_schubert]], [[Lorenzo Da Ponte|http://www.freebase.com/view/en/lorenzo_da_ponte]])

 * Use the [[composer|http://www.freebase.com/view/music/composer]] and [[librettist|http://www.freebase.com/view/opera/librettist]] types for these.

* Songwriters, lyricists, composers of popular music and film music contributors (e.g. [[Sammy Cahn|http://www.freebase.com/view/en/sammy_cahn]], [[John Williams|http://www.freebase.com/view/en/john_williams]]).

 * Use the [[songwriter|http://www.freebase.com/view/music/songwriter]] type for songwriters, lyricists and composers of popular music

 * Use the [[film music contributor|http://www.freebase.com/view/film/music_contributor]] type for film music contributors.

* Individuals who have released albums that are not musical in nature such as comedy albums and audio books (e.g. [[George Carlin|http://www.freebase.com/view/en/george_carlin#/music/artist]], [[Charles Laughton|http://www.freebase.com/view/en/charles_laughton]]).

* Disc jockeys and video jockeys (e.g. [[Jason Mizell|http://www.freebase.com/view/en/jason_mizell]], [[Paul van Dyk|http://www.freebase.com/view/en/paul_van_dyk]], [[Ananda Lewis|http://www.freebase.com/view/en/ananda_lewis]]).

 * Use the [[broadcast artist|http://www.freebase.com/view/broadcast/artist]] type for these.

* Dancers who have released musical albums and compilations of musical tracks performed by persons other than themselves.

* Collaborations. For example, the artists [[Queen|https://www.freebase.com/m/0dbfvt]] and [[David Bowie|https://www.freebase.com/m/01vsy7t]] collaborated on a single [[Under Pressure|https://www.freebase.com/m/01sc2nw]]. They should be represented as two artists, rather than creating a new "Queen and David Bowie" artist.

* Kinds of performers or groups who do not have specific persons for members such as [[troubadours|http://www.freebase.com/view/en/troubadour]], [[jug bands|http://www.freebase.com/view/en/jug_band]]).


## Properties

* **Musical Genres**: expects [[Musical genre|http://www.freebase.com/type/schema/music/genre]]; genres with which this artist is primarily associated. This is subjective to a large degree, so please don’t delete the genres that others have listed. Discuss the artist instead.

* **Place Musical Career Began**: expects [[Location|http://www.freebase.com/type/schema/location/location]]; where the band formed or where the soloist began his career.

* **Albums**: expects [[Musical Album|http://www.freebase.com/type/schema/music/album]]; the albums recorded by and credited to this artist.

* **Record Labels**: expects [[Record label|http://www.freebase.com/type/schema/music/record_label]]; labels for which this artist has recorded.

* **Active as Musical Artist (start)**: expects Date/Time; the beginning of the artist’s recording career.

* **Active as Musical Artist (end)**: expects Date/Time; the end of the recording or peforming career, if known.

* **Musical Artist Home Page**: expects Webpage; the official home page or pages for this artist; this should not be fan pages, lyrics sites, or other related sites, but a site created by the artist, their agency, or their label for official communication.

* **Web Page for Music**: expects Webpage; sites where one can download or buy recordings by this artist.

* **Album Contributions**: expects [[Musical Contribution|http://www.freebase.com/type/schema/music/recording_contribution]]; this compound value type notes contributions of an artist to an album, such as vocals or instruments played. This can include both albums primarily released by this artist or albums on which this artist performed as a guest musician.

* **Tracks Recorded**: expects [[Musical Track|http://www.freebase.com/type/schema/music/track]]; tracks recorded by and credited to this artist.

* **Track Contributions**: expects [[Musical Track|http://www.freebase.com/type/schema/music/track]]; for recording specific contributions to a track, such as vocals or instruments played.

* **Concert Tours**: expects [[Concert Tour|http://www.freebase.com/type/schema/music/concert_tour]]; for concert tours this artist has undertaken.
 
* **Supporting Artists**: expects [[Musician|http://www.freebase.com/type/schema/music/musician]]; musicians who have performed in supporting roles with this artist, such as performing in a backing band on a tour 
