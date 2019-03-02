### Default prefix: `<`
- `<help` - lists all commands
    - `command-name` - shows command's help page

**All commands are provided using the following template:**

- **`<main-command`**
	 - `argument` - variable
	 - **`argument`** - option

**Commands available only for server admins:**
- **`<prefix`** - changes the prefix
	- `new-prefix` - (max 1 character)
- **`<logger`** - sets server logs channel
	- `#channel` - log channel
	- **`disable`** - disables logger
- **`<clean`** - deletes last n messages on the channel
	- `amount` - number of messages
- **`<lang`** - changes the language
	- `code` - language code of your choice 
	(currently available codes: en_US, pl_PL)
- **`<cmd`** - commands availability management
	- **`disable`** - disables command
		- `command`
	- **`enable`** - enables command
		- `command`
- **`<top`** `loadall` - loads all messages ever sent on the server
	(can take same time, depends on the server's size)

**Utils commands:**
- **`<ping`** - checks bot's ping to discord servers
- **`<info`** - shows user's info page
	- `@user` - mention of the user
		
**Fun commands:**

- **`<tomek`**
- **`<tomasz`**
- **`<asuna`**
- **`<kojima`**
- **`<neko`**
- **`<h`** (nsfw)
- **`<mc`**
- **`<apex`**
- **`<random-waifu`**
- **`<topgames`**
- **`<top`** - shows ranking of the best spammers on the server
		- `max` - amount of users to print

Work in progress