# MVP v1 Specs

![](https://i.ibb.co/fXvbRWG/Screenshot-2024-03-01-at-22-59-57.png)

## Requirements to run
This will require either Linux, Windows, or Mac OS to run. 
There will be downloadables for:
* Linux
* Windows
* Mac OS

## Downloadable
A zip file that can be unzipped to a simple directory called `Knower` which contains the following:
* A directory called `data_source` to drop text documents of various types into
* A directory called `conversations` which will hold all user conversations
* A file called `history.txt` that will have a log of all the following events with the date and time appended to it:
  * conversations _(started, openned, closed, deleted)_
  * prompt 
  * response 
  * file name of file added to `data_source` 
  * file name of file deleted from `data_source` 
* The Knower executable 
* A vector database
* Mistral 7b
> * Other items?

## App Functionality
There is a very minimal chat app that allows the user to chat with all of the data that was added to the `data_source` folder. It consists of:
* A **chat window** that will show the messages
* A **text field** to write prompts (with faint placeholder text "Enter a prompt")
* A **left sidebar** to hold previous conversations with the title "Convos" left aligned in the header at the top of the bar.
  * Each conversation will be titled by the text of the first prompt and truncated with ... when it runs out of space. Maybe it can wordwrap for 3 lines though to give the user more context.


### Initial default UX
Upon the first time running Knower the following will be true:
* the left sidebar will contain no conversations in it
* the text field will be in focus with a blinking cursor ready for the user to start writing their first prompt

### After entering first prompt UX
A new conversation will appear at the top of the left sidebar.

### Deleting a conversation
The user just has to hover over the conversation in the left sidebar and a 45x45px **X** icon will appear superimposed over the top left of it. When the user clicks the icon, the conversation will be deleted. 

### Creating a new conversation
If the user wants to create a new conversation, there will always be a **+ New convo** button that takes up the full width of the left sidebar and located just below the left sidebar header. 

### Running Knower after having used it once
When the user runs Knower any time after using it and having created conversations in the past, it will load with a fresh blank conversation. 

## Background processes
### Checker and puller
If anything new was added to `data source` Knower is notified and proceeds to suck it into the vector DB. 
### Event Logger
A logger that writes all of the previously outlined events to the `history.txt` file
### Deleter
When the user deletes a conversation from the UI, the conversation in the `conversations` folder will get deleted


