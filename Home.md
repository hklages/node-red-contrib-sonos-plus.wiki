![PLAYER](https://user-images.githubusercontent.com/17273119/64766601-8ce8ba00-d546-11e9-92e3-fc6f68f1717a.png)

## Summary
A set of [NodeRED](https://nodered.org/) nodes to control [SONOS](https://www.sonos.com) player in your local WLAN. 

Testing is done on Raspberry Pi and then deployed to the Homematic CCU3 running [RedMatic](https://github.com/rdmtc/RedMatic)

The functions are grouped into 5 nodes.
- _Config_ node: Select SONOS player, stores serial number or IP address
- _Control player_ node: Execute basic SONOS player commands (e.g. play, stop, pause, join/leave group ...)
- _Get status_ node: Get information about the current state of SONOS player (e. g. playing, volume, groups, song info, media info, ...)
- _Manage queue_ node: Performs queue performs (e. g. activate queue and start playing, get queue information, insert into queue)
- _Manage radio_ node: Performs radio performs (e. g activate a TuneIn radio, Amazon Prime radio station, ... )

Testing is done on Raspberry Pi and used on [Homematic](https://www.eq-3.com/) CCU3 with [Redmatic](https://github.com/rdmtc/RedMatic)

## Recommendations
1. Have a look at the [commands](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Nodes-and-Commands) and  [How To](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/How-To) and read the [SONOS Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/SONOS-Concept) to understand: 
- the difference between the SONOS queue and stations (= radio, streams).  
- the "My Sonos" favorites (stations, playlists, albums, songs)

2. Use "My Sonos" for stations, playlists, ...

3. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes. If you don't assign an IP address you will receive a warning every time, the IP address is being requested from SONOS player.

4. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

5. For debugging set log level to "debug" in settings.js.

## Planned but not committed roadmap
- 2019-08 COMPLETED Update to the newest version of dependencies (node-sonos), use My_SONOS to select radio stations, use TuneIn Radio id to select radio stations, improve debugging, logging capabilities, fix join_group, leave_group and get group information
- 2019-09 COMPLETED Insert SONOS, Music Library, and Amazon Prime standard playlist into SONOS queue, Activate line-in
- 2019-09/10 STARTED Notification
- 2019-09/10 Spotify functionality
- 2019-09/10 STARTED More queue handling, playlist handling
- 2020: Merge/cooperate with other SONOS nodeRED packages 

