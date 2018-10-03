# Background and Objective
Librivox is a group of worldwide volunteers who read and record public domain texts creating free public domain audiobooks for download from their website and other digital library hosting sites on the internet. The objective of this project is to make Librivox books available through an Amazon Alexa skill. Amazon Alexa is a voice assistant device that can answer natural language questions, play music and run third-party developer authored voice-driven applications, called Skills. This project aims to develop an Alexa skill that will allow searching and playing Librivox audio books on the Alexa device. Information about the Librivox project and Alexa developer skills can be [here](https://librivox.org/pages/about-librivox/) and [here](https://developer.amazon.com/alexa-skills-kit).

# Features
This skill - let's call it 'Free Books' should strive at a minimum to achieve a basic feature set that people have come to expect from an audio book player. The paradigm difference here being that Free Books is a voice driven application as opposed to a conventional user interface driven one. The skill must allow the user to search for a book by some criteria (author, title, genre, etc), page through search results and allow them to decide what book they would like to be read, ask to start play the book, and later on pause and resume a book. It would be really cool if the Skill can remember where the user left off in their previous session and resumed from the previous position in the book. 

# Design Considerations
Some of the functions of this skill would be as follows:
* Search for a book
** By name
** By author
** By genre
** By recency
* Search result paging
* Playing a book (Previously searched book of a random book)
** Play
** Pause
** Resume
** Stop
* User state management
** Support pause/resume 
** Support resume playing in a new session (Alexa 'Launch FreeBooks', 'Continue playing')

## Books Search

Search must be powered either by a Librivox/Archive public API that is functionally rich, performant and highly available in order to support searching for books across many attributes like author, genre, etc. The alternative is to build a database consisting of all the books available in Librivox with a structure that is optimal to support current and future search capabilities for the Alexa skill.

Review of existing APIs:

1. Librivox ID search

````

````

**Limitations**
* Must know the id of a book
* Section mp3 links are either unavailable or broken in many results


2. Librivox authors search

To allow searches by author (first name and last name), 

**Limitations**
Only allows exact last_name search and I got 0 response for a valid query, so not sure how well tested the API is

````
https://librivox.org/api/feed/authors?format=json

{"authors":[{"id":"13487","first_name":"Richard","last_name":" Mayde","dob":"0","dod":"0"},
````

````
https://librivox.org/api/feed/authors?last_name=Mayde&format=json
{"authors":[]}
````

3. Full export of all books 

````
https://librivox.org/api/feed/audiobooks
````

**Unknowns**
Paging support

4. Search by title

This API returns items in archive with the title being searched for. There are multiple book ids that might be valid Librivox books which might require more queries to librivox

````
artofwar_1402_librivox
art_of_war_librivox
artofwar3_pc_librivox
art_war_ps_librivox
```

Response abridged 
````
https://archive.org/advancedsearch.php?q=title%3A%22art+of+war%22&fl%5B%5D=identifier&sort%5B%5D=&sort%5B%5D=&sort%5B%5D=&rows=50&page=1&output=json

{"responseHeader":{"status":0,"QTime":90,"params":{"query":"title:\"art of war\"","qin":"title:\"art of war\"","fields":"identifier","wt":"json","rows":"50","start":0}},"response":{"numFound":280,"start":0,"docs":[{"identifier":"artofwar00sunt"},{"identifier":"cd_the-art-Havoc_legionnaire"},{"identifier":"winampskin_art_of_war_by_h2o"},{"identifier":"iuma-the_art_of_war"}]}}
````

**Limitation**
* Can't search by genre, author first and last name since those are Librivox concepts?
* 


I opted to build a complete database to support search functions inside the skill for a few reasons: 
0. Lack of easy to find and understand API documentation. 
1. Archive's metadata API is rich but needs an identifier
2. I didn't find API to limit Archive searches to only Librivox artifacts
3. Although Librivox 
2. I didn't find a public bulk data export API.
3. The [metadata](http://blog.archive.org/2013/07/04/metadata-api/#read) API requires an identifier 
4. Many of the API examples I came across seems to be geared for UX based client application development and contained material 
5. 



In order to support very fast book search across arbitrary dimensions, it might be imperative to have all the books available in either a relational or NoSQL database that the Skill can query. Ideally we would just query the books database backing Librivox applications, but I have found working their APIs to be quite challenging and found their documentation lacking. It also appears to be that the more authoritative metadata about Librivox books and the section mp3 files themselves are hosted on archive.org. With my limited experience with both APIs, I ended up having to use a combination of API calls against both services to build up a database that I felt had the optimal representation of books suited for the Skill.

With these assumptions, I proceeded to write a script that builds the database and stores it in S3 with the intention of using Amazon's S3 Select (SQL over S3 files) as the database for the Skill

If anyone in the community has

# Voice interaction

Here are some proposed user voice interactions with the Free Book Alexa skill

**Session**

U: Alexa, ask Free Books to read a book 
A: Playing '<Title>'

The skill plays a random book from the book database


# Resources

https://librivox.org/api/info
https://archive.org/help/json.php
https://blog.archive.org/developers/



# 





