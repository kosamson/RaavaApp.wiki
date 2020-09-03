Raava enables for local file-based logging of different user/server events in your local directory of RaavaApp. Logs for all servers which Raava is added to can be found by default in the RaavaApp directory: `RaavaApp\serverlogs\`. 

Logs for each specific server that Raava is connected to are located in a folder labeled by the server's unique ID. For example, the Discord server that has the ID `123456789` will have their respective log files stored in the directory: `RaavaApp\serverlogs\123456789`.

## Logging Events

### \@everyone/\@here Logging
Whenever a user sends a mass-ping on the server through the `@everyone` or `@here` commands, Raava will log their Discord username + discriminator, and a timestamp of when their message containing the mass-ping was sent in the file: `evLog.txt`. 

### Member Removal Logging
Whenever a user is kicked, banned, leaves, or is removed in some other fashion, Raava will log their Discord username + discriminator, and a timestamp of when they were removed in the file `leaveLog.txt`.

### Message Deletion Logging
Whenever a message is deleted inside a server, Raava will log the message author's Discord username + discriminator, time of their message, channel the message was sent to, and a timestamp of when the message was deleted in the file `msgDeleteLog.txt`.

### Message Edit Logging
Whenever a message is edited inside a server, Raava will log the message author's Discord username + discriminator, channel the message was sent to, the content of the message before and after it was edited, and a timestamp of when the message was edited in the file `msgEditLog.txt`. **NOTE:** Message edit events will only be logged if the edited message was sent after Raava was brought online (Raava was connected to the Discord client before the message was sent).

## Accessing Logs
Raava's logs can be accessed in two ways: Directly from the local RaavaApp directory, or using the `+printlog` command.

### Local Directory Access 
All log files are stored inside the RaavaApp directory under the relative path `RaavaApp\serverlogs\*SERVER_ID*` where SERVER_ID corresponds to the ID of the server whose logs you wish to view. Details on which local log file corresponds to which log event can be seen under the **Logging Events** subsection of this page.

### printlog Command
Logs can also be accessed from the Discord client using the `printlog` command. After successful execution of `printlog`, the log will be sent to the Discord channel where the command was invoked in a code block format. 

`printlog` takes two arguments to operate. The first argument is a keyword that corresponds to which log you wish to view. The current access keywords to specific logs are:

* **everyone** - \@everyone/\@here log
* **edit** - Message Edit log
* **delete** - Message Delete log
* **leave** - Member Removal log

The second argument is optional, and corresponds to how many log entries you wish to view. `printlog` will print the first *X* log entries -- with *X* corresponding to the integer sent in as the second argument -- of the log specified in the previous argument. If the input integer for this argument is either left blank or greater than the amount of entries present in the specified log, the entire log will be printed.

An example of a successful execution of this command in a Discord text channel would be: 

```+printlog everyone 3```

This would print the first three entries of the \@everyone/\@here log to the text channel where the command was invoked.