# **Reputation**
## _Events_
### on_member_join
 - Sends a DM to the new member of the guild, directing them to the rules and role sections of the server
 - Creates a document for the user in the userData collection section of the database

### on_member_leave
 - Sends a DM to the member saying goodbye, won't work if they do not accept messages from people out of the servers they are in
 - Deletes the member's document in the userData collection section of the database

### on_member_update
 - Updates any relevant information in the database that the user is a part of

### on_server_join
 - Loops through every member of the server and creates a default document for the member in the userData section of the database

### on_message
 - On member message sent, there is 1 added to the number of messages that the user sends in the discord
 - On member message sent, there is also 1 added to the reputation of the user, if there is a special word in the message the user has a random chance to gain 0-20 extra points

## _Commands_
### .repOnOff [On/Off]
 - **Administrator use only**
 - Turns the reputation system on and off on the server, allows for any combination of capitalization of "on" and "off"
 - The reputation system will still keep track of messages even when turned off, so users will still accumulate more reputation if the system is turned off at some point. On bot join it will start collecting reputation info.
 - The default system status is **FALSE** on server join

### .gamble [amount]
 - Member can only gamble <= the amount of rep that they have
 - Member has a random chance of gaining or losing reputation

### .repRemove [member] [amount]
 - **Administrator use only**
 - If you want to remove all the reputation, you can just put a larger number than what they have and it'll set them to 0
 - If the member has no reputation then the bot will respond with an error

### .repGive [member] [amount]
 - **Administrator use only**
 - Increases the amount of reputation that a member has in the server