![sonos](https://user-images.githubusercontent.com/17273119/68068183-0cc71f80-fd53-11e9-8c51-bfa1681c3646.png)

## Introduction
**`node-red-contrib-sonos-plus`** is a set of [NodeRED](https://nodered.org/) nodes to control [SONOS](https://www.sonos.com) player in your local network. 

Works well with [RedMatic!](https://github.com/rdmtc/RedMatic/blob/master/README.en.md)

The **functions** are grouped into 7 nodes.
- _Config_ node: Select SONOS player, stores serial number or IP address
- **Universal** node: Executes SONOS player commands in group mode by default and uses also SONOS player names. This node will step by step replace _Manage Radio_, _Manage_Queue_, _Get Status_ node and take over many functions from _Control Player_ node. In stage 1 (3.0.0) the basics are available. 
- _Control Player_ node: Execute basic SONOS player commands (e.g. play, stop, pause, join/leave group, play notification, ...) and in addition set the led light, activate the line in.
- _Get Status_ node: Get information about the current state of SONOS player (e. g. playing, volume, groups, song info, media info, ...)
- _My Sonos_ node: Use My Sonos to queue playlists, albums, tracks or stream radio stations from Spotify, Amazon, Google, Napster, Mucic Library.... 
- _Manage Queue_ node: Performs SONOS queue related commands (e. g. activate SONOS queue and start playing, get SONOS queue information, insert into the SONOS queue, set play mode, ... )
- _Manage Radio_ node: Performs radio related commands (e. g activate a TuneIn radio, ... )

## Recommendations
1. Have a look at the [Nodes and Commands](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.-Nodes-and-Commands) and  [How To](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/B.-How-To-and-Examples). Read the [SONOS Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/C.-SONOS-Concept) to understand: 
- the difference between the SONOS queue and stations (= radio, streams).  
- the "My Sonos" favorites (stations, playlists, albums, songs)

2. Use "My Sonos" for stations, playlists, albums, songs ...

3. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes. If you don't assign an IP address you will receive a warning every time, the IP address is being requested from SONOS player.

4. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

5. For debugging set log level to "debug" in settings.js.

## Planned but not committed roadmap
- 2020-xx DELAYED Events (change track, ...)
- 2020-04 STARTED Group/play notification improvements (3.0.0
- 2020-01 STARTED Merge/cooperate with other SONOS nodeRED packages for e.g. text to speech

## Implementation History
- 2020-03 COMPLETED Text to Speech as a flow in combination with release 3.0.0
- 2020-02 COMPLETED More service e. g. Napster, new node My Sonos
- 2020-02 COMPLETED Special commands like CROSSFADE, NIGHT, ...  
- 2019-12 COMPLETED Spotify functionality
- 2019-09 COMPLETED More queue handling, playlist handling
- 2019-09 COMPLETED Insert SONOS, Music Library, and Amazon Prime standard playlist into SONOS queue, activate line-in, play notification. 
- 2019-08 COMPLETED Update to the newest version of dependencies (node-sonos), use My_SONOS to select radio stations, use TuneIn Radio id to select radio stations, improve debugging, logging capabilities, fix join_group, leave_group and get group information

## Testing
Testing is done on Raspberry Pi4 and then deployed to the Homematic CCU3 running [RedMatic](https://github.com/rdmtc/RedMatic/blob/master/README.en.md).