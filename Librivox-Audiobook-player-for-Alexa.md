# Objective 
Librivox is a group of worldwide volunteers who read and record public domain texts creating free public domain audiobooks for download from their website and other digital library hosting sites on the internet. The objective of this project is to make Librivox books available through an Amazon Alexa skill. Amazon Alexa is a voice assistant device that can answer natural language questions, play music and run third-party developer authored voice-driven applications, called Skills. This project aims to develop an Alexa skill that will allow searching and playing Librivox audio books on the Alexa device. Information about the Librivox project and Alexa developer skills can be [here](https://librivox.org/pages/about-librivox/) and [here](https://developer.amazon.com/alexa-skills-kit).

# Features
This skill - let's call it 'Free Books' should strive at a minimum to achieve a basic feature set that people have come to expect from an audio book player. The paradigm difference here being that Free Books is a voice driven application as opposed to a conventional user interface driven one. The skill must allow the user to search for a book by some criteria (author, title, genre, etc), page through search results and allow them to decide what book they would like to be read, ask to start play the book, and later on pause and resume a book. It would be really cool if the Skill can remember where the user left off in their previous session and resumed from the previous position in the book. 

# Books database

In order to support very fast book search across arbitrary dimensions, it might be imperative to have all the books available in either a relational or NoSQL database that the Skill can query. Ideally we would just query the books database backing Librivox applications, but I have found working their APIs to be quite challenging and found their documentation lacking. It also appears to be that the more authoritative metadata about Librivox books and the section mp3 files themselves are hosted on archive.org. With my limited experience with both APIs, I ended up having to use a combination of API calls against both services to build up a database that I felt had the optimal representation of books suited for the Skill.

With these assumptions, I proceeded to write a script that builds the database and stores it in S3 with the intention of using Amazon's S3 Select (SQL over S3 files) as the database for the Skill


If anyone in the community has

# Voice interaction

Here are some proposed user voice interactions with the Free Book Alexa skill

**Session**

U: Alexa, ask Free Books to read a book 
A: Playing '<Title>'

The skill plays a random book from the book database





# 





