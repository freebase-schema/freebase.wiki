## Album (/music/album)
***
##Type Definition

A [[Musical Album|http://www.freebase.com/type/schema/music/album]] refers to a collection of [[Musical Tracks|http://www.freebase.com/type/schema/music/track]] (recordings of [[Compositions|http://www.freebase.com/type/schema/music/composition]]) released in a common format such as Compact Disc or LP. An album is typically associated with a single [[Musical Artist|http://www.freebase.com/type/schema/music/artist]] unless it is a compilation, which is a collection of tracks by various artists. (These albums will not have a value for the Artist property at all.)

This type is distinct from [[Musical Release|http://www.freebase.com/type/schema/music/release]] which represents the various pressings or releases of an album. Musical Album is the more general type, however, in some cases there is only one release of an album--in which case a topic may be typed both Musical Album and Musical Release, or only as a Musical Album.

Please do not use this type for spoken word recordings, including stand-up comedy and audiobooks.

## Properties

* **Artist**: expects [[Musical Artist|http://www.freebase.com/type/schema/music/artist]]; the artist primarily responsible for this album. There should be no "various artists" pseudo-artist in Freebase; multi-artist compilations should simply have no value for this property.

* **Initial Release Date**: expects Date/Time; the first release of this album. If it was released on different dates in different countries, this should be the first such date.

* **Genre**: expects [[Musical genre|http://www.freebase.com/type/schema/music/genre]]; the genre or genres with which this album is associated. This is subjective; please do not delete a genre with which you disagree, but discuss the album instead.

* **Release Type**: expects [[Musical Album Type|http://www.freebase.com/type/schema/music/album_release_type]]; one of a short list of types of album releases, such as single, EP, album, live album, or compilation.

* **Buy or download Web page**: expects Webpage; a Web page where one can buy or download the contents of this album. This should not be a site with only samples and no option to buy, or with only some tracks from this album (which should be associated with the individual tracks), nor should it be a page about the album (which belongs in the more general Web page property).

* **Releases**: expects [[Musical Release|http://www.freebase.com/type/schema/music/release]]; releases of the same album. This may include remastered, extended, bowdlerized, or variant international releases of the album.
