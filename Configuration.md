Having trouble configuring NovaGuilds?

First run!<br/>
The plugin will disable itself, because it uses MySQL by default. Check your plugins/ directory, find NovaGuilds and edit config.yml. Toggle database type to SQLite if you don't want to use MySQL.

Groups:

You can add unlimited amount of groups and just give players permissions to use them.
Default group needs no permissions. Every custom group requires permission like: novaguilds.group.GROUPNAME
money - Money required to create a guild (Uses Vault, supports every Economy plugin)
items - Items required to create a guild
 format:
 ITEMNAME AMOUNT
 For example 'Diamond 5' will make the player pay five diamonds to create a guild.


`default: #this is default`
`    money: 0`
`    items:`
`     - dirt 1`
`   vip: #novaguilds.group.vip`
`    money: 0`
`    items:`
`     - cobblestone 5`