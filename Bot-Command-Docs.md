Commands use the registered panel API key of the author. 
All commands follow a basic `?command subcommand argument` structure. For example, `?user register A0D10C8...`

Commands that take a channel as an argument will default to the current channel that the command is sent in if no channel is specified.

### User (?user)

**register** _apikey_

Registers an API key with the bot, associating it with your account and enabling you to run commands.
* apikey - Your Pterodactyl panel API key. See [Getting Started](https://github.com/Ineptitech/pterrible-issues/wiki/Getting-Started#register-your-api-key) for more info.

unregister
Removes your API key from the bot. Takes no arguments.

**info**

Shows information about the API key of the user running the command. This does not reveal sensitive information outside of bot DMs, but it's best not to use it in public channels. Takes no arguments.

**servers**

Shows a list of servers that you (your API key) have permission to access. This can be used to find server IDs for use in other commands. Takes no arguments.

**verify** _serverid_

Verifies that your registered API key is valid and working.
* serverid (optional) If specified, prompts the bot to verify access to that particular server.

### server (?server)
