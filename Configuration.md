# Having trouble configuring NovaGuilds?

If you don't know what something like: `lang.name` is:
```YAML
lang:
 name:
```

### First run!
The plugin will turn itself to FLAT storage (based on files), because it uses MySQL by default. Check your plugins/ directory, find NovaGuilds and edit config.yml. Toggle database type to SQLite if you don't want to use MySQL.

### Storage and MySQL configuration
Available storage types: `flat` `mysql` `sqlite`<br/>
If primary storage type fails 3 times when connecting, secondary will turn itself on.<br/>
Use `host: localhost` if you're running MySQL server on your machine.

Example configuration:
```YAML
datastorage:
 primary: mysql
 secondary: flat
mysql:
 host: mysql.myserverdomain.com
 port: 3306
 database: myserverdatabase
 username: admin
 password: ngrulez123
 prefix: novaguilds_
```

### Translation
Choose one of available translations listed in config and type it's name in `lang.name`, or [create a custom one](https://github.com/MarcinWieczorek/NovaGuilds/wiki/Custom-translations).
All official translations can be automatically switched on when detected in Essentials' config. 

### Groups
This topic has it's own page: https://github.com/MarcinWieczorek/NovaGuilds/wiki/Groups

### Blocked commands
Add your blocked commands to `region.blockedcmds`. Every entry has to start with `-`.<br/>
Change it to `blockedcmds: []` to disable.

### Interaction
`denyinteract` block right clicking chosen types of blocks<br/>
`denymobdamage` block hitting mobs<br/>
`denyriding` deny rightclicking (riding) mobs (using shears on sheep is disabled by default)<br/>