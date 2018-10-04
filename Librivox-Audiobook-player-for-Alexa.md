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
* Find a book by genre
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

* Find a book by genre

I did not find a public API to search books by genre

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

In general, I felt that a lack of adequate documentation, no published latency SLA and functional incompleteness makes it hard to rely on the public APIs for a production Skill. [I'm happy to be proven wrong here]. Due to these reasons, I decided to run a batch job to collect metadata about every book in Librivox using a combination of APIs from Librivox and Archive and persisting them in AWS S3. I then plan to use S3 Select (SQL on S3 objects) to query the books

### Implementation

The script is implemented in Python. It starts with a collection of books from Librivox, and calls archive APIs to get section mp3 information. It normalizes some keys to make them easier to query with SQL over JSON

Get book meta-data from Librivox

````python
def get_books(limit, offset):
	url="https://librivox.org/api/feed/audiobooks?limit={}&offset={}&extended=true" \
		.format(limit, offset)
	response=requests.get(url)
````

Get an internet archive id for a book

````python
def find_ia_id_from_title(title):
	_params={'q' : title,'fl[]': 'identifier','page': 1,'output': 'json'}
	url='https://archive.org/advancedsearch.php'
	response=requests.get(url, params=_params)
	_json = json.loads(response.content)
	docs=_json['response']['docs']
	lib_docs=list(filter(is_librivox, docs))
	if len(lib_docs) > 0:
		# Testing all potential librivox ids until a valid one is found 
		for doc in lib_docs:
			if is_id_valid(doc['identifier']):
				return doc['identifier']
	return None
````

Get Section Mp3 metadata

````python
def get_sections(ia_id):
	# get file server base path
	path = get_ia_file_server_base_path(ia_id)

	# find section mp3 names
	sections={}
	url="http://archive.org/metadata/{}/files".format(ia_id)
	response=requests.get(url)
````
We then persist the book in S3

````python
BUCKET='librivox-audiobooks-db'
KEY='books.json'

s3=boto3.resource('s3',aws_access_key_id=os.getenv('AWS_ACCESS_KEY_ID'),
	aws_secret_access_key=os.getenv('AWS_SECRET_ACCESS_KEY'))
response=s3.Bucket(self.BUCKET).upload_file('books.json', self.KEY)
````

An example book in S3 looks like this

````json
We finally persist all books in S3 where a book JSON looks like this https://gist.github.com/ranjitiyer/c1054835adf15cf5e05ae3d20c02c70b

````json
{
  "id": 56,
  "title": "Secret Garden",
  "description": "Mary Lennox is a spoiled, middle-class, self-centred child who has been recently orphaned. She is accepted into the quiet and remote country house of an uncle, who has almost completely withdrawn into himself after the death of his wife. Mary gradually becomes drawn into the hidden side of the house: why does she hear the crying of a unseen child? Why is there an overgrown, walled garden, its door long locked? (Summary by Peter)",
  "num_sections": 27,
  "sections": {
    "1": {
      "number": 1,
      "name": "01 - There Is No One Left",
      "url": "https://ia600204.us.archive.org/15/items/secret_garden_version2_librivox/secretgarden_01_burnett_64kb.mp3"
    },
     . . 
    "28": {
      "number": 28,
      "name": "28 - In The Garden, Part 2",
      "url": "https://ia600204.us.archive.org/15/items/secret_garden_version2_librivox/secretgarden_27b_burnett_64kb.mp3"
    }
  },
  "authors": [
    "Frances Hodgson Burnett"
  ],
  "genres": [
    "Children's Fiction"
  ],
  "totaltime": "9:08:25"
}
````

This allows us to query books using SQL. In the example below, we obtain a random book to play (to possibly support 'Play random book' feature)

````python
r = s3.select_object_content(Bucket=BUCKET,
            Key=KEY,
            ExpressionType='SQL',
            Expression="select * from s3object limit 1",
            InputSerialization = {'JSON': {"Type": "LINES"}},
            OutputSerialization = {'JSON': {"RecordDelimiter": "|"}},
    )
````

We can now easily search by authors (first and last name), genres

````SQL
select title from books where title like %keyword%
select title from books where description like %keyword%
````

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





