_Table of contents_

[[TV Domain|TV Domain]]

[[Film Domain|Film Domain]]

[[TV vs Film|TV vs Film]]
## Introduction

As of August 2013 TV and Film Domains in Freebase contain 17M and 16M facts respectively. TV domain has 2 million topics, Film domain has 1 million topics. We will explore these domains to understand which facts can be found withing each of them.   

## TV Domain in Freebase

----------TV Domain definition goes here  ---------

Freebase currently contains nearly 55k instances of TV Programs. TV programs include regular broadcasts (e.g. TV news), TV series (shows) or miniseries, television specials, made-for-TV movies and infomercials. A TV program is subdivided into seasons and each season contains a number of episodes. 

[The X-Files](https://www.freebase.com/m/07g9f#/tv/tv_program) is an example of a TV program with 9 seasons and 202 episodes. Slight deviations from this schema are formed by multipart TV episodes, which constitute a part of a regular TV show. [The Pirate Planet](https://www.freebase.com/m/0m541#/tv/multipart_tv_episode) is an example of a mutipart TV episode, a 4-part serial of the television series [Doctor Who](https://www.freebase.com/m/02906#/tv/tv_program). Each of the four parts is typed as [TV episode](https://www.freebase.com/m/01xrzlb).  

## TV vs. Film

For a list of things that are TV programs, refer to [Freebase Wiki](https://github.com/freebase-schema/freebase/wiki/tv-tv_program) on TV program. For a list of things that are films, refer to [Freebase Wiki on Films](https://github.com/freebase-schema/freebase/wiki/film-film). 

It is important to differentiate between films which had been adapted from TV series of the same name. [The X-Files (Film)](https://www.freebase.com/m/0443v1#/film/film) was adapted from the TV series [The X-Files (TV Series)](https://www.freebase.com/m/07g9f) 

A Film can be co-typed as a TV episode, if it was released both independently and as part of a TV program: [Lawrence of Arabia](https://www.freebase.com/m/0bx0l) was a film released in 1962 and then later as an episode of the [Family Classics](https://www.freebase.com/m/02ryvsw) show. <insert screenshot>

Film and TV episode types can also be asserted on a topic for a pilot episode of a TV show (depending on the circumstances of it's initial presentation or subsequent re-release) - [The Seinfeld Chronicles](https://www.freebase.com/m/066j_j) is the pilot episode of the sitcom [Seinfeld](https://www.freebase.com/m/072kp) . The pilot episode features several differences from the rest of the series.  

## TV Domain: Types and Properties

<tbd>

## Resources

Check out how FB topic [House (TV Series)](https://www.freebase.com/m/04p5cr) is displayed in different sources.

**IMDB 																	**[http://www.imdb.com/title/tt0412142/](http://www.imdb.com/title/tt0412142/)**      											****	   **

**Wikipedia**

[http://en.wikipedia.org/wiki/House_(TV_series)](http://en.wikipedia.org/wiki/House_(TV_series))**                                                                                                **

**TVRage																	****     **[http://www.tvrage.com/House](http://www.tvrage.com/House)	**											****	TVDB**

[http://thetvdb.com/?tab=series&id=73255](http://thetvdb.com/?tab=series&id=73255)

                                                

## Examples

#### **Same name, different entities **

(TV series vs. Episode from another show) 

       

 

[Monarch: The Big Bear of Tallac](https://www.freebase.com/m/0vxgbyv) - TV Series with 26 episodes,[ IMDB](http://www.imdb.com/title/tt0298695/),[ AnimeEncyclopedia](http://www.animenewsnetwork.com/encyclopedia/anime.php?id=1944) vs. [Monarch: The Big Bear of Tallac](https://www.freebase.com/m/07mfb9z) - an episode of TV Series of the same name as [1] but released later (45 episodes),[ Seton Doubutsuki](http://www.freebase.com/m/07ch3tq),[ IMDB](http://www.imdb.com/title/tt0888959/),[ AnimeEncyclopedia](http://www.animenewsnetwork.com/encyclopedia/anime.php?id=2144)

### Episode numbers are different

[Question permalink](http://ensemble.freebase.com/direct/56854df8203c46cbbe90d4d1dc711b89/ag5zfnJhamEtcG9ydGljb3JKCxIEVGFzayJAZmI4YmI2OTdhNjc1YzY3MjA5N2M1YjhkYjFmNGE2ZTU4MzYyNDcyYzVjZDdmNDhiMTUxNmQyMThkMWNjZjAyMQw)

What happened is the production number is 02 and the order of airing for the first season, it is 19. One site is using the production creation date, the other the first air date:[ http://en.wikipedia.org/wiki/List_of_He-Man_and_the_Masters_of_the_Universe_episodes](http://en.wikipedia.org/wiki/List_of_He-Man_and_the_Masters_of_the_Universe_episodes) lists episodes in production order but shows the air dates not matching production order. A common problem for US TV programs.