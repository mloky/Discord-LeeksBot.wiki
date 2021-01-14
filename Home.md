## About
LeeksBot is a Discord bot for Maplestory Mobile Discord servers built using [discord.py](https://discordpy.readthedocs.io/en/latest/). The bot presents schedules and information on upcoming events/additions for the game. Additional features are being planned that will be available soon.

Commands use the ? prefix and can only be used in server channels, not as direct messages. Multiple aliases may be available for each commands. For a full list of commands and aliases, they are available by using  `?help` for list of commands and `?help <command>` for more information about the command.

## Commands

### Admins/Moderators
* `?start`

Use after inviting the bot into server. Initializes the bot by letting it check if it has required permissions in at least one channel in the server. Bot will not respond to other commands unless this command has been used by any admin/moderator of server

* `?deletemsg`

Deletes the most recent 50 messages from the channel that the command was used.

***

### Any user
* `?hello`

Greets user.

* `?apple`

Displays the list and image (if available) of the next Golden Apple.

* `?royal`

Displays the list and image (if available) of the Next Royal Style.

* `?hair, ?face`

Displays the list and image (if available) of the Next Royal Hair/Face

* `?event <initials>`

Empty initials will display the list of scheduled events/packages. Appending the initials of an event to the command will list any additional information (if available).

* `?codeword`

Link to monthly update sheets (if available)

More features are coming soon!