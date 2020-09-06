# **Message Management**

## _Event_
This section of the bot keeps track of messages sent in the discord server. On message send the bot will parse through the member's message and look for any words in the message to see if they match any of the words in the file **BadWords.txt**. This file's sole purpose is to keep track of permutations and combinations of inappropriate words.

The bot will give out embedded warnings to users and delete the message, then keep track of the message ID, username, and content of the message that was sent, in the mongo database.


## _Commands_
This is the section of commands that are displayed in the Message Management section of the .help menu.

### .hello
 - When used the bot will just respond to the user that sent the message and say "hello"

### .delete [number]
 - (Anyone who has message management permissions can use this command)
 - When called the command takes in one parameter, the number of messages that need to be deleted. The max number of messages that can be deleted is **100** messages.
 - There are later plans to add a function to this message to allow it to delete only specific members messages

### .profanityFilterOnOff [On/Off]
 - (Anyone who has administrator permissions can use this command)
 - When called the command takes in one parameter, "on" or "off" (can be any type of capitalization). This will make the bot start looking at messages and giving warnings to users who use profanity on the server.