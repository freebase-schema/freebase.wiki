## Musical Contribution  (/music/recording_contribution)
***
## Type Definition

[[Musical Contribution|http://www.freebase.com/view/music/recording_contribution]] is a compound value type which defines a performance on a [[Musical Album|http://www.freebase.com/view/music/album]]  by a [[Musical Artist|http://www.freebase.com/view/music/artist]] , and [[Track Contribution|http://www.freebase.com/view/music/track_contribution]]  is a compound value type which defines a performance on a [[Musical Track|http://www.freebase.com/view/music/track]]  by a [[Musical Artist|http://www.freebase.com/view/music/artist]] . Typically this is used for artists other than the primary credited artist, but it might also be used for detailed information about what instruments different band members played on an album or track.

As compound value types, Musical Contribution and Track Contribution link together other types. Instances are not typically named topics in their own right, and they are typically manipulated in the context of the artist, album, or track, though they can be edited directly.

## Properties

* **Contributor**: expects [[Musical Artist|http://www.freebase.com/view/music/artist]]; the artist who performed on the album or track.

* **Album (on Musical Contribution only)**: expects [[Musical Album|http://www.freebase.com/view/music/album]]; the album on which the artist performed.

* **Track (on Track Contribution only)**: expects [[Musical Track|http://www.freebase.com/view/music/track]]; the track on which the artist performed.

* **Role**: expects [[Musical Performance Role|http://www.freebase.com/view/music/performance_role]] ; the instruments or voice parts played or sung by the artist; this can have multiple values.
