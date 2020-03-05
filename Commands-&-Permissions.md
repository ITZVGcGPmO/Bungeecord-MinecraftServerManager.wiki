# Commands & Permissions
## Server-Specific Permission Nodes
```
^msm.<servername>.denyreconnect - /relog
msm.<servername>.exec - /exec [servername] <command>
msm.<servername>.favicon - /favicon [servername] <favicon-url>
msm.<servername>.motd - /motd [servername] <new-motd>
msm.<servername>.restart - /restart [servername]
msm.<servername>.start - /start <servername>
msm.<servername>.stop - /stop [servername]
msm.<servername>.* - "all of the above"
```
* [parameter] - optional
* \<parameter\> - mandatory
* "distribution" - one of the following: ["paper"] - {serverjar.txt}-line1
* "mcversion" - a minecraft version supported by the distribution, or "latest" - {serverjar.txt}-line2
* "distversion" - a version of the distribution which is supported, or "latest" - {serverjar.txt}-line3
* "restricted" - require `bungeecord.server.<servername>`: ["true", "false"] - {bungee_restricted}-exists
* {filename} - relevant file name
* ^ - inverse permission node

## Administrator Permission Nodes
```
msm.<servername>.reconnectothers - /relog <player>
msm.<servername>.create - /create <servername> [distibution] [mcversion] [distversion] [restricted]
msm.<servername>.delete - /delete <servername>
msm.*.* - "all commands for all servers"
msm.reload - /msm reload
msm.* - "all permissions"
```