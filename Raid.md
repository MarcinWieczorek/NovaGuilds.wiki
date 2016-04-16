In order do destroy a guild, you have to raid it until it loses all lives and gets destroyed.<br/>
Configuring raids we will work with `raid:` section in config.yml

### Mechanics
First of all, two guilds need to have a war. It can be simply started with a command. The war is only the status.<br/>
To destroy a guild they have to raid each other.<br/>
Every guild has it's protection after being created (24h by default). After this time a raid can be started.
A certain amount of players from defender guild have to be online, though when the raid starts and they log out, there's nothing to be done to prevent defeat. It can be set with `minonline`.<br/>
All the attackers need to do is stay on opponent's region until the raid finishes. If all of them get killed, the progress will reset. The BossBar will indicate the progress.<br/>
The vault can be destroyed with TNT only during raid.

### How to disable raids?
`enabled: false`

### Guild points for raid
After winning a raid certain amount of points is being transferred to the attacker guild.<br/>
`pointstake: 100`

### Time required to finish a raid
If the multipler is set to 1.00 with one player attacking 100 seconds will be needed. With more players on guild's region it will take less time (It gets multiplied).<br/>
`multipler: 1.00`

### Resting time
After a successful raid defender guild is resting for 24h by default.</br>
`timerest: 24h`

### Raid timeout
When attackers retreat or get killed and no one is left the progress will reset. After some time the raid is over, defender is the winner obviously.<br/>
`timeinactive: 30s`

### PVP
Players get extra points and money for PVP during raid.<br/>
It's +X% for each kill.
```yaml
pvp:
 bonuspercent:
  money: 5
  points: 5
```