# Basics - 💠
The configuration settings in the basics section are required and must be defined in your `server.cfg` file, in order for server to work properly.

### Hostname
Set the server name, which is visible to other players.
``` 
hostname SCP Vanilla Server
```
### Port
Set the server port it will listen on. By default: 50021.
```
port 50021
```
### Mapseed
Change the mapseed of the server, leave blank to be randomly generated. By default: Isn't set.
```
mapseed Texting
```
### Nocheat
Disable console ingame, use only when needed. By default: 0.
```
nocheat 1
```
### Voice
Enable or disable voice chat in the game. By default: true.
```
voice false
```
### Maxplayers
Sets the maxium amount of players that can play on the server at the same time. By default: 16.
```
maxplayers 16
```
### Jumpmode
Enables or disables the JUMP feature, if enabled players can jump in to unplayable zones. By default: true.
```
jumpmode true
```
### Difficulty
Changes the difficulty the server is running. By default: safe.
```
difficulty safe
```   
### Tickrate
Changes the tick speed of the server. Impacts the performance. By default: 64.
```
tickrate 64
```
### Breach
Enables or disables the Breach gamemod. By default false.
```
breach true
```
# Advanced - 🔰
This options are not required for server to run, however they are useful.

### Introenabled
Enable or disable the Intro. By default: 0.
```
introenabled 0
```
### Timeout
Changes the time required to time out. By default: 60000.
```
timeout 60000
```
### Password
Sets the password for the server. By default: Isn't set.
```
password SuperStrongPassword
```
### Gravity
Change gravity on server, avoid putting high numbers. By default: 0.0023.
```
gravity 0.0023
```
### Rconpassword
Enable/change the rcon console password. By default: Isn't set.
```
rconpassword StrongPassword123
```
### Keepinventory
Enable or disable keep inventory feature. By default: 0.
```
keepinventory 1
```
### Mapsize
Change the map size. By default: 4.
```
mapsize 2
```
### Gamestate
Change the game state of the server. By default: Isn't set.
```
gamestate Started
```
### Description
Add or change server description. By default: Isn't set.
```
description Join this super duper server.
```
### Weburl
Add or change the server web url. By default: Isn't set.
```
weburl https://google.com
```
### Custommap
Use custom map instead of randomly generated. Warning performance heavy. By default: Isn't set.
```
custommap big.cbmap2
```
### Script
Load server scripts. By default: Isn't set.
```
script fun.gsc
```
# Breach mode - 💥
Settings that change breach gamemode a little, settings are not required.

### Breachlight
Makes facility brighter in breach mode. By default: false.
```
breachlight true
```
### Breachchat
Enables or disables chat in breach gamemod. By default: 1.
```
breachchat 1
```
### Breachtime
Change the time of the breach mode round. By default: 900000.
```
Breachtime 900000
```
### Breach_onlydeathmatch
Change breach gamemod to deathmatch one. By default: false.
```
breach_onlydeathmatch false
```
# Optional - 🔅
This options are optional, and shouldn't be change unless needed.

### Stacksize
Change the stack size in server. By default: Isn't set.
```
stacksize 8192
```
### Voice_quality
Used to change the voice quality. By default: 44000.
```
voice_quality 44000
```
### Logsoff
Disable saving of the log file. By default: 0.
```
logsoff 0
```
### Longculling
Disable culling system, NOT RECOMMENDED. By default: Isn't set.
```
longculling 0
```