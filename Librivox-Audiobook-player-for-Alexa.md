# Background and Objective
Librivox is a group of worldwide volunteers who read and record public domain texts creating free public domain audiobooks for download from their website and other digital library hosting sites on the internet. The objective of this project is to make Librivox books available through an Amazon Alexa skill. Alexa is a voice assistant device from Amazon that can answer natural language questions, play music and run third-party developer authored voice-driven applications, called Skills. This project aims to develop an Alexa skill that to allow searching for and playing Librivox audio books on the Alexa device. Information about the Librivox project and Alexa developer skills can be [here](https://librivox.org/pages/about-librivox/) and [here](https://developer.amazon.com/alexa-skills-kit).

# Features
This skill, let's call it 'Free Books', should at a minimum strive to provide features that users have come to expect from an audio book player in general. However, the paradigm difference here being that Free Books is a voice driven application as opposed to a conventional user interface driven one. A voice driven audio book player must allow the user to search for books by criteria (author, title, genre, etc), support paging through search results, play the book (this one is obvious!), and pause and resume.

# Design Considerations
Some of the core functions of this skill would be to:
* Search for a book
  * By name
  * By author
  * By genre
  * By recency
* Page through search results
* Play a book
  * Play
  * Pause
  * Resume
  * Stop
* Manage user state
  * Persist information like book, chapter, current offset inside a chapter to support pause and resume.
 * Support resume playing in a new session (Alexa 'Launch FreeBooks', 'Continue playing')

## Books Search

The search features of the skill can either be implemented with a combination of Librivox/Archive public APIs or by building a-priori, a private books database local to the skill (with a mechanism to keep it current) to support advanced searches and low latency responses.

Review of public APIs:

In order to make a good design choice, it is important to discuss examples of how users might search for books on Free Books. (The examples assume that the skill has already been launched via the voice command __'Alexa, launch Free Books'__

* Find a book by author <first/last name>
* Find a <genre> book
* Find a book by title <full title|key words>
* Play a book (a random book)

Most exploratory search queries will return a multi-record result set that the user must be allowed to page through and select the book they want to play. I'm proposing that creating a private copy of the entire Librivox books database tuned to support fast and rich queries is the optimal design choice. I first start by stating some reasons as to why the existing Librivox and Archive public APIs for book searches isn't optimal. Let's work through the above examples and understand the challenges in using the public APIs.

* Find a book by author <first/last name>

This could be achieved by searching librivox by the author's last name. This API doesn't seem to support first_name searches and in a test query with a valid last name, I got no responses back. It's unclear to if the API is functionally complete and adequately tested.

````javascript
https://librivox.org/api/feed/authors?last_name=Mayde&format=json
{"authors":[]}
````

To prove this author exists, I previously ran a query to get back all the authors in Librivox

````javascript
https://librivox.org/api/feed/authors?format=json
{"authors":[{"id":"13487","first_name":"Richard","last_name":" Mayde","dob":"0","dod":"0"},
````

* Find a <genre> book

I could not find a public API to support this search.

* Find a book by title 

Archive support tile search but the results include non-librivox items as well, so additional querying is required to filter in a valid book. For example, searching for the book 'Art of War' returned at least 4 books with the following ids.


````javascript
https://archive.org/advancedsearch.php?q=title%3A%22art+of+war%22&fl%5B%5D=identifier&sort%5B%5D=&sort%5B%5D=&sort%5B%5D=&rows=50&page=1&output=json
{"responseHeader":{"status":0,"QTime":90,"params":{"query":"title:\"art of war\"","qin":"title:\"art of war\"","fields":"identifier","wt":"json","rows":"50","start":0}},"response":{"numFound":280,"start":0,"docs":[{"identifier":"artofwar00sunt"},{"identifier":"cd_the-art-Havoc_legionnaire"},{"identifier":"winampskin_art_of_war_by_h2o"},{"identifier":"iuma-the_art_of_war"}]}}

artofwar_1402_librivox
art_of_war_librivox
artofwar3_pc_librivox
art_war_ps_librivox
````

In addition to these I've experimented with a few other APIs
* Export all books
````javascript
https://librivox.org/api/feed/audiobooks
````
* Get book metadata from Librivox
````javascript
https://librivox.org/api/feed/audiobooks?id=47
```` 
* Get book metadata from Archive 
````javascript
http://arhive.org/metadata/artofwar_1402_librivox
```` 

In general here are my observations with the available public APIs:
1. Lack of adequate documentation. 
2. Librivox seems to have good metadata but many books lack section mp3 information if have broken links. 
3. I didn't find a public bulk data export API that contains all the fields I needed to support search features in the Skill.

Due to these reasons, I decided to run a batch job to collate metadata about every book in Librivox using a combination of APIs from Librivox and Archive and persist in a structure optimal for querying from the Skill.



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





