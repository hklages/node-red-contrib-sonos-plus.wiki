![sonos](https://user-images.githubusercontent.com/17273119/68068183-0cc71f80-fd53-11e9-8c51-bfa1681c3646.png)

# 0. Abstract
**`node-red-contrib-sonos-plus`** is a set of [Node-RED](https://nodered.org/) nodes to control [SONOS](https://www.sonos.com) player in your local network. 

Works well with [RedMatic!](https://github.com/rdmtc/RedMatic/blob/master/README.en.md)

The picture is a prototype based on `node-red-dashboard` and `node-red-contrib-sonos-plus`.

# 1. Nodes, Commands, Properties

Now there are only three nodes:  
- **Config** node, providing the serial number and ip (static!) address of a SONOS player
- **Universal** node, providing household, groups and player related commands.
- **My Sonos** node, providing My Sonos and Music library related commands. 

The old nodes "Control Player", "Get Status", "Manage Queue", "Manage Radio" are depreciated and will be removed soon.

## Config Node
You can search in your local network for available SONOS players.
 
Entering a valid, **static** ip address avoids player discovery during flow restart. That means less resources and higher stability.

## Universal and My Sonos Node

Commands can be selected in the node or provided in the incoming msg - `msg.topic`. Commands are for instance: `group.play`, `group.play.track`, `group.get.playbackstate`.

All group commands (prefix group.) act on the coordinator of the according group. You can use the group command also for stand alone player (coordinator is the only member of that group). As default the config node provides the player. You can override that with `msg.playerName`

> The new **default mode** for incoming messages is: 
> - `msg.topic` holds the command
> - `msg.payload` holds the "state/message" like on/off, uri, ...

# 2. Recommendations
1. Have a look at the [Nodes and Commands](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.-Overview) and  [How To](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/B.-How-To-and-Examples). Read the [SONOS Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/C.-SONOS-Concept) to understand: 
- the difference between the SONOS queue and stations (= radio, streams).  
- the "My Sonos" favorites (stations, playlists, albums, songs)

2. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes. 

3. Use the SONOS app and "store" your music (playlists, album, tracks, ...) in **My Sonos**. That enables you to easily use acitvate and use them. It works for many Musik services (Spotify, Napster, TuneIn, Apple, ...)

4. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

5. For debugging set log level to "debug" in settings.js.


# 3. Understanding the examples
To better understand the flows, here is some information about my current installation:<br/>

**Players**
| SONOS player name | config node name | type |
| :---------------- | :--------------: | ---: |
| Küche | coordinator | Play:5 |
| Wohnzimmer | living | Beam |
| Bad | bath | Play:3 |
| variable | variable | Play:1 |

Usually, Küche, Wohnzimmer, Bad are grouped with coordinator is Küche. Variable is stand alone.

The **music library** is hosted on a NAS system. 

**My Sonos Playlists:**
- Spotify: Daily Mix 2, GloomySunday
- Amazon: Best of Prime Music, Neu in Prime Music
- Napster: 20 Jahre Napster
- Music Library: MLAdele, ML10CC
- Sonos: SonosDido, SonosMix<br/>

**My Sonos Stations:**
- TuneIn: Radio Arabella, B5, Bayern 3, hr 3, NDR 2, NonStopOldies, SWR3
- Amazon: Best of Lovesongs, Pop-Hits, Entspannter Pop, Gute-Laune-Pop
- Radioplayer: 1A Fitness Hits

**My Sonos Album**
- Spotify: Daily Mix, Adele
- Amazon: Thriller, HERZ KRAFT WERKE
- Music library: Diamond Life

**My Sonos Tracks**
- Spotify: Angi
- Napster: Dust in the Wind
- Amazon: Blowin' in the Wind


# 4. Planning 
- 2020-xx DELAYED Events (change track, ...)
- 2020-01 DELAYED Merge/cooperate with other SONOS Node-RED packages for e.g. text to speech

## History
- 2020-10 COMPLETED group management is now super easy with household.create.group
- 2020-06 COMPLETED selection of commands - consolidation of nodes
- 2020-06 COMPLETED group mode for all relevant commands (prefix group.)
- 2020-05 COMPLETED play notification in combination with polly
- 2020-04 COMPLETED Text to Speech as a flow in combination with release 3.0.0
- 2020-02 COMPLETED More service e. g. Napster, new node My Sonos
- 2020-02 COMPLETED Special commands like CROSSFADE, NIGHT, ...  
- 2019-12 COMPLETED Spotify functionality
- 2019-09 COMPLETED More queue handling, playlist handling
- 2019-09 COMPLETED Insert SONOS, Music Library, and Amazon Prime standard playlist into SONOS queue, activate line-in, play notification. 
- 2019-08 COMPLETED Update to the newest version of dependencies (node-sonos), use My_SONOS to select radio stations, use TuneIn Radio id to select radio stations, improve debugging, logging capabilities, fix join_group, leave_group and get group information

# 5. Testing
Testing is done on Windows10 and then deployed to the Homematic CCU3 running [RedMatic](https://github.com/rdmtc/RedMatic/blob/master/README.en.md).