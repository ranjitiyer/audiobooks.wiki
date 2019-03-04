# Features

## Search by title
* Intent: PlayTitleIntent
* Slots: title

_Example interactions_

**Exact match**  
 
User: Play title _Secret Garden_ OR Play _Secret Garden_  
Alexa: [Dialog Confirmation] Did you say _Secret Garden_?  
User: Yes  
Alexa: I found the book _Secret Garden_. Should I play it?  
User: Yes  
<Play Directive to start playing book>

**Keyword match**    

User: Play title _Garden_
Alexa: [Dialog Confirmation] Did you say _Garden_?  
User: Yes  
Alexa: I found N books with the word Garden in its title.  
1 Book Title 1 
2 Book Title 2
. . .  
Do you want me to read the next N titles?   
User: No. Play 2 (or book title).
User. Play 2