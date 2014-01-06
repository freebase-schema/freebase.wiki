[[Table of Contents]]
*  [What is a film...and what isn't?](#wiki-whatisafilm)
 1. [Music Videos](#wiki-musicvideos) 
 1. [Concerts](#wiki-concerts)
 1. [Documentaries](#wiki-documentaries)
 1. [TV episodes](#wiki-tvepisodes)
* [Disambiguating film properties:how to find out if two films are the same](#wiki-disambiguating)
* [Actors/personal appearances](#wiki-actorpa)
* [Story by property](#wiki-storyby)
* [Release date property](#wiki-reldate)
* [Genres](#wiki-genre)



<a name="whatisafilm"/>
# What is a film...and what isn’t ?

 

If you were asked to identify if a topic is a film or not, you would probably say “no problem”. We all have an idea of what a film is and we can find a detailed explanation in the <a href="http://en.wikipedia.org/wiki/Film" target="_blank">Wiki definition</a> or the <a href="https://github.com/freebase-schema/freebase/wiki/film-film" target="_blank">FB film schema definition in the Wiki </a>. We all know without doubt that 

<a href="https://www.freebase.com/m/07cz2"target=_blank">The Matrix </a> <a href= http://www.youtube.com/watch?feature=player_embedded&v=UM5yepZ21pI" target="_blank"><img src="http://img.youtube.com/vi/UM5yepZ21pI/0.jpg"  alt="The Matrix" width="240" height="180" border="10" /> </a> is a film

In Freebase, the film type has many properties, including the cast and crew (all people who contributed to the film at some point), and many other details such as the release date,languages and run time. But before we assign the film type to a topic, we need to be sure that it is really a film. In this section, we will try to help you decide for some edge cases if a topic should be considered as film or not.

So let’s see if we can figure out if the following are films: 

<a name="musicvideos"/>
## Music videos

What about a <a href="http://en.wikipedia.org/wiki/Music_video" target="_blank">music video </a> like <a href="https://www.freebase.com/m/0n1qpk5" target="_blank"> Smooth Criminal : </a>

<a href= http://www.youtube.com/watch?feature=player_embedded&v=sj4zNWW2nvY" target="_blank"><img src="http://img.youtube.com/vi/sj4zNWW2nvY/0.jpg"  alt="Smooth Criminal" width="240" height="180" border="10" /> </a>

Is that a film too ? Could we consider this as a short film, like <a href="https://www.freebase.com/m/0643vq7" target="_blank"> Snap ? </a>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=NmxX2r-uD8I" target="_blank"><img src="http://img.youtube.com/vi/NmxX2r-uD8I/0.jpg"  alt="Snap" width="240" height="180" border="10" /> </a>


At first glance, we would say yes, since we have actors and a plot. However, let us look at the first sentence of the <a href="https://www.freebase.com/film/film"target="_blank">Freebase schema definition for film </a> : "A film is a release of a visual narrative composed of a series of moving images that is considered a complete presentation **and is intended to be classified as a film**".
In the case of the music video, since it was created for the purpose of promoting the song, and not with the intention to be classified as film,  it is part of the music domain and should be typed as <a href="https://www.freebase.com/m/05k5h7g" target="_blank"> music/music_video instead.

=> In short, a Music Video is NOT a film

<a name="concerts"/>
##  Concerts	

What about concerts that were filmed like the <a href="https://www.freebase.com/m/02r1fkd" target="_blank">Concert for Diana</a> ?

<a href=""http://www.youtube.com/watch?feature=player_embedded&v=QV2xGqapeHk" target="_blank"><img src="http://img.youtube.com/vi/QV2xGqapeHk/0.jpg"  alt="Concert for Diana" width="240" height="180" border="10" /> </a>

As we can read in the <a href="https://github.com/freebase-schema/freebase/wiki/film-film" target="_blank">Github Wiki on films</a>, "Musical concert films, often a special broadcast on a TV network, straight-to-video release or a special film event presentation **are films**". 
We should however note that we don't have actors. All musicians are entered as personal appearances with him/herself appearance.

=> In short, concert films ARE valid films. 

<a name="documentaries"/>
## Documentaries

What exactly is a documentary ? From the <a href="http://en.wikipedia.org/wiki/Documentary"target="_blank">Wiki description</a> we see that a documentary film is a  broad category of "nonfictional motion pictures intended to document some aspect of reality, primarily for the purposes of instruction or maintaining a historical record". So a documentary is a special category of films .

In Freebase, documentaries are films with the <a href="https://www.freebase.com/m/0jtdp"target="_blank">documentary</a> genre like <a href="https://www.freebase.com/m/05q7yr2"target="_blank">Food,Inc</a>. 

<a href=""http://www.youtube.com/watch?feature=player_embedded&v=5eKYyD14d_0" target="_blank"><img src="http://img.youtube.com/vi/5eKYyD14d_0/0.jpg"  alt="Food,Inc" width="240" height="180" border="10" />

Many of the properties will be the same as for all films (producer, director...), but the big difference is that we will rarely find actors in documentaries :

- People appearing in the documentary with him/herself role will ALWAYS be personal appearances, not actors.
- The only time we will find actors in a documentary is when a scene is enacted, and then it will be clearly stated that the actors played the role of x.

=> In short, documentaries are films, but most of the time without actors, only with personal appearances.

<a name="tvepisodes"/> 
## TV episodes

According to the <a href="http://en.wikipedia.org/wiki/Episode" target=_blank>Wiki definition</a>, an "episode  is a part of a dramatic work such as a serial television or radio program". 
So a regular tv episode is not a film as it is created as part of a TV program and not as a standalone film.
But what about a TV pilot like <a href="https://www.freebase.com/m/05zz1_6" target=_blank>Little House on the Prairie</a> ? 

<a href=""http://www.youtube.com/watch?feature=player_embedded&v=WxNBzhtOmdU" target="_blank"><img src="http://img.youtube.com/vi/WxNBzhtOmdU/0.jpg"  alt="Little House on the Prairie Pilot" width="240" height="180" border="10" />

This episode could just as well be a film, it doesn't necessarily require the later episodes to be complete. For this kind of TV episode that can also be considered a stand-alone movie, we will consider the topic as a film and co-type with TV episode.

=> In short: TV episodes are films when they are also standalone films.