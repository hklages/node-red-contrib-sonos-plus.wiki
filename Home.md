## Demonstrator

![Panorama](https://user-images.githubusercontent.com/17273119/95011173-15913700-062f-11eb-9ca8-039cfa59b7ce.png)

## Abstract

**`node-red-contrib-sonos-plus`** is a set of [Node-RED](https://nodered.org/) nodes to control [SONOS](https://www.sonos.com/) player in your local network.

Works well with [RedMatic!](https://github.com/rdmtc/RedMatic/blob/master/README.en.md). This package is in no way connected to or supported by Sonos Incorporation.

Highlighs

- Add your playlist, album, station from Spotify, Napster, Amazon, Deezer,... to "My Sonos" using the original SONOS app. Play any of these items by using the "My Sonos" node (command mysonos.export.item) in combination with "Universal node" (command group.play.export).

- Music-Library, SONOS-Playlists, TuneIn Radio stations are supported.

- Group players by using their SONOS-Playernames- change many properties such as trebble, bass, ...

The picture above is a demonstrator based on [dashboard](https://flows.nodered.org/node/node-red-dashboard) and [sonos-plus](https://flows.nodered.org/node/node-red-contrib-sonos-plus).

## Quickstart

### Config Node For Every Player

You can search in your local network for available SONOS player (ports should be open). Entering a valid, **static** ip address avoids player discovery during flow restart. That means less resources and higher stability.

Further information: [Config node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.3-Config-Node)

### Universal and My Sonos node

This packages treats stand alone player and groups in a similar way - all group commands also work on stand alone player.

Commands such `group.play`, `group.play.track`, `group.get.playbackstate`, `mysonos.export.item` can be selected in the node dialog (field Commands) or provided in the incoming msg.

States such as on, off, URI, _SONOS player name_ ... can be entered in the node dialog (field State) or provided in the incoming message.

The new **default mode** for incoming messages is:

- `msg.topic` holds the command
- `msg.payload` holds the "state/message" like on/off, uri, ...

Further information about [Universal node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.1-Universal-Node) or [My Sonos node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.2-My-Sonos-Node)

### Play a TuneIn Radio Station ( simple test to verify installation)

<img src= https://user-images.githubusercontent.com/17273119/95672270-bb98f000-0b9f-11eb-9be3-a20cae859dba.png width="45%" height="45%"/>

- Wire an inject node together with universal node.
- Open the universal node and
  - edit field config node
    - Push the search button, wait and select your player
    - Recommended: enter the corresponding ip address in the ip field
    - Give a speaking name to the config node - here 'kitchen'
    - Add the config node (Add button)
  - As command select 'group.play.tunein'
  - As state enter 's24896' - Done!

<img src= https://user-images.githubusercontent.com/17273119/95679838-b8205b80-0bd5-11eb-94ec-c0d43b1156c7.png width="34%" height="34%"/> <img src=https://user-images.githubusercontent.com/17273119/95679843-b9518880-0bd5-11eb-9e65-cf2714d5989b.png width="45%" height="45%"/>

Flow export: `[{"id":"6c6411b9.0804b","type":"inject","z":"978eb95a.7e19f8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":180,"y":120,"wires":[["b86ed224.83d2c"]]},{"id":"b86ed224.83d2c","type":"sonos-universal","z":"978eb95a.7e19f8","confignode":"88e9fa70.4a53e8","compatibilityMode":false,"command":"group.play.tunein","state":"s24896","stateType":"str","name":"","x":370,"y":120,"wires":[[]]},{"id":"88e9fa70.4a53e8","type":"sonos-config","z":"","name":"kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

### Start Playing Songs from the _SONOS-Queue_ (must not be empty!)

<img src= https://user-images.githubusercontent.com/17273119/95672268-bb005980-0b9f-11eb-8dfe-f05fd5c319f8.png width="45%" height="45%"/>

- Wire an inject node together with universal node.
- Open the universal node and
  - Reuse the config node 'kitchen' from above
  - As command select 'group.play.queue'

Flow export: `[{"id":"99c2ca9b.f70388","type":"inject","z":"978eb95a.7e19f8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":181,"y":221,"wires":[["a4ba410a.87d84"]]},{"id":"a4ba410a.87d84","type":"sonos-universal","z":"978eb95a.7e19f8","confignode":"88e9fa70.4a53e8","compatibilityMode":false,"command":"group.play.queue","state":"s24896","stateType":"str","name":"","x":364,"y":221,"wires":[[]]},{"id":"88e9fa70.4a53e8","type":"sonos-config","z":"","name":"kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

### Play any item from My Sonos

<img src= https://user-images.githubusercontent.com/17273119/95672269-bb98f000-0b9f-11eb-86b8-085d26aba723.png width="45%" height="45%"/>)

Use the official SONOS app and add stations, albums, playlists, songs, ... to the My Sonos tab (the one with the star). You can then use this node to select and play the  item - selection is by part of the title. Assuming that you added the station "KEXP" to My Sonos.

- Wire an inject node together with my sonos and with universal node.
- Open the universal node and reuse the config node 'kitchen' from above
  - As command select group.play.export
- Open the mysonos node and
  - Reuse the config node 'kitchen' from above
  - As command select mysonos.export.item
  - As state use 'KEXP' - the name of the My Sonos item, could be part of it

<img src= https://user-images.githubusercontent.com/17273119/95679839-b8b8f200-0bd5-11eb-8d78-9043f57524a2.png width="40%" height="40%"/>  <img src=https://user-images.githubusercontent.com/17273119/95679840-b8b8f200-0bd5-11eb-8a7b-ceb3bfbd793f.png width="45%" height="45%"/>

Flow export: `[{"id":"f367b.ef37b985","type":"inject","z":"978eb95a.7e19f8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":180,"y":321,"wires":[["807a5104.6e8f9"]]},{"id":"182e34b.6e09dcb","type":"sonos-universal","z":"978eb95a.7e19f8","confignode":"88e9fa70.4a53e8","compatibilityMode":false,"command":"group.play.export","state":"","stateType":"str","name":"","x":570,"y":321,"wires":[[]]},{"id":"807a5104.6e8f9","type":"sonos-manage-mysonos","z":"978eb95a.7e19f8","confignode":"88e9fa70.4a53e8","compatibilityMode":false,"command":"mysonos.export.item","state":"KEXP","stateType":"str","name":"","x":360,"y":321,"wires":[["182e34b.6e09dcb"]]},{"id":"88e9fa70.4a53e8","type":"sonos-config","z":"","name":"kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

### Group 2 Player

<img src= https://user-images.githubusercontent.com/17273119/95672266-ba67c300-0b9f-11eb-989d-774ecb356810.png width="45%" height="45%"/>)

Assuming you own 2 SONOS player and did create 2 config nodes named 'kitchen' / 'living' and the SONOS player names (see SONOS app) are 'Küche', 'Wohnenzimmer'.

- Wire an inject node together with universal node.
- Open the universal node and
  - Reuse the config node 'kitchen' from above
  - As command select household.create.group
  - As state use 'Küche,Wohnen'

<img src= https://user-images.githubusercontent.com/17273119/95679842-b8b8f200-0bd5-11eb-8545-27929b7e44b5.png width="45%" height="45%"/>)

Flow export: `[{"id":"2d329f5a.67a8f","type":"inject","z":"978eb95a.7e19f8","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":181,"y":422,"wires":[["11c69f7a.0a4871"]]},{"id":"11c69f7a.0a4871","type":"sonos-universal","z":"978eb95a.7e19f8","confignode":"88e9fa70.4a53e8","compatibilityMode":false,"command":"household.create.group","state":"Küche,Wohnzimmer","stateType":"str","name":"","x":391,"y":422,"wires":[[]]},{"id":"88e9fa70.4a53e8","type":"sonos-config","z":"","name":"kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Recommendations

- Read the [SONOS Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/C.-SONOS-Concept) to understand:
  - The difference between the _SONOS-Queue_ and stations.  
  - The "My Sonos" favorites (stations, playlists, albums, songs)
- Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes.
- Use the SONOS app and "store" your music (playlists, album, tracks, ...) in **My Sonos**. That enables you to easily use actvate and use them. It works for many Musik services (Spotify, Napster, TuneIn, Apple, ...)
- Use the standard "catch node" to catch all errors and warning and get informed e. g. via email
- For debugging set log level to "debug" in settings.js.

## Definitions & Values

WordToBeExplained    |Meaning
:------------------ |:---------
SONOS-Playername    |The SONOS player name being shown in the app, e. g. Küche. Don't Mix it up with the SONOS config node name.
SONOS-Queue         |The one and only (per player) SONOS queue.
SONOS-Playlist      |A playlist, created inside the SONOS system. Is available on all player in household
Music-Library       |The build in music library" - usually based on one or more NAS server
My-Sonos            |The "My Sonos" favorites - see SONOS-App, tab with star shape. Has categories Recently Played, Albums, Audiobooks, Playlists, Podcasts, Shows, Songs, Stations, , ...
coordinator         |In every group (also when stand alone) there is exactly one coordinator
joiner              |All non-coordinator in a group. There are none in a group with 1 player (stand alone player)
stereopair          |Two players bind together - each for left/right channel. They act as one player (the other one is hidden)
URI                 |A Uniform Resource Identifier (URI) is a string of characters that unambiguously identifies a particular resource. To guarantee uniformity, all URIs follow a predefined set of syntax rules, but also maintain extensibility through a separately defined hierarchical naming scheme (e.g. http://). <https://en.wikipedia.org/wiki/Uniform_Resource_Identifier>
UUID                |A universally unique identifier (_UUID_) is a 128-bit number used to identify information in computer systems such as 'RINCON_949F3EC13B9901400'
UDN                 |Unique Device Name such as 'uuid:RINCON_949F3EC13B9901400' (uuid:\<UUID\>)

### Group Volume

Although it is the average of all player volumes any change to it will taken in account the relation of player volumes to each others captured as a special point in time. You can create a new snapshot with group.create.snapvolume.

See also: [Understanding group volume](https://community.webcore.co/t/sonos-group-volume-control/14341)

### Values

Type               |Valid values
:------------------|:-----------
Player with TV     |'Sonos Beam'  'Sonos Playbar'  'Sonos Playbase'  'Sonos Arc'
Playback states    |'stopped'  'playing'  'paused_playback'  'transitioning'  'no_media_present'
SONOS queue modes  |'NORMAL' 'REPEAT_ONE' 'REPEAT_ALL'  'SHUFFLE'  'SHUFFLE_NOREPEAT'  'SHUFFLE_REPEAT_ONE'
Actions            | 'Set' 'Stop' 'Pause' 'Play' 'X_DLNA_SeekTime' 'Next' 'Previous' 'X_DLNA_SeekTrackNr'

