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

 

If you were asked to identify if a topic is a film or not, you would probably say “no problem”. We all have an idea of what a film is and we can find a detailed explanation in the <a href="http://en.wikipedia.org/wiki/Film" target="_blank">Wiki definition</a> or the <a href="https://www.freebase.com/film/film" target="_blank">FB film schema definition</a>. 

In Freebase, the film type has many properties, including all people who contributed to the film at some point, as well as details such as the release date and runtime. But sometimes, it is not that clear if a topic is to be classified as film or not. 

So let’s see if we can figure out if the following are films: 

<a name="musicvideos"/>
## Music videos
What about a <a href="http://en.wikipedia.org/wiki/Music_video" target="_blank">music video </a> like <a href="http://www.youtube.com/watch?v=sj4zNWW2nvY" target="_blank">this one? </a> Is that a film too ?Could we consider this as a short film, like <a href="http://www.youtube.com/watch?feature=player_embedded&v=NmxX2r-uD8I" target="_blank">Snap ?</a>


At first glance, we would say yes, since we have actors and a plot. However, since it was created for the purpose of promoting the song, it is part of the music domain and should be typed as <a href="https://www.freebase.com/m/05k5h7g" target="_blank"> music/music_video instead.

=> In short, a Music Video is NOT a film

<a name="concerts"/>
b. Concerts	

What about concerts that were filmed like the <a href="https://www.freebase.com/m/02r1fkd" target="_blank">Concert for Diana</a> ?
As we can read in the FB Wiki on films, "Musical concert films, often a special broadcast on a TV network, straight-to-video release or a special film event presentation are films". 
We should however note that we don't have actors. All musicians are entered as personal appearances with him/herself appearance.

=> In short, concert films ARE valid films. 

<a name="documentaries"/>
c. Documentaries

What exactly is a documentary ? From the <a href="http://en.wikipedia.org/wiki/Documentary"target="_blank">Wiki description</a> we see that a documentary film is a  broad category of "nonfictional motion pictures intended to document some aspect of reality, primarily for the purposes of instruction or maintaining a historical record". So a documentary is a special category of films.

In Freebase, documentaries are films with the documentary genre. 

<a name="tvepisodes"/> 
d. TV episodes