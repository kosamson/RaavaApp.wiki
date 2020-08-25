The command prefix for Raava's commands is '+'. For example, in order to execute the help command, you would type: `+help` in a Discord text channel that has Raava added to their server.

* **cring** - Sends a message containing the phrase "CRING" to the text channel where this command was called.

* **cringreact** - Adds the reaction: `C R I N G` (using Discord's regional indicator letter emojis) to the message prior to the message invoking this command. Deletes the message that calls this command after adding reactions. 

* **help** - Default help command for information about Raava and its associated commands. Sends a direct message (DM) to the command caller containing a link to this README document and a list of Raava's commands.

* **getavatar \[USER_ID\]** - Retrieves and sends the respective server member's icon image. Input parameter is the respective server member's Discord ID (can be retrieved by right-clicking on the user and clicking "Copy ID") .

* **postcring** - Sends a random "YOU POSTED CRING" image to the text channel where this command is called.

* **servericon** - Retrieves and sends the respective server's icon image where this command is called.

* **shutdown** - Disconnects Raava Bot's Discord Client connection and shuts the bot down. *Only available to members who have the `Administrator` role permission in the respective server(s) which Raava is connected to*.