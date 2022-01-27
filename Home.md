## Demonstrator

Left hand side is based on Home Assistant Lovelace, right hand side on Node-RED dashboard.

![Panorama](https://user-images.githubusercontent.com/17273119/150780206-e52568f9-7655-4621-b9d9-8a548cc68588.png)

## Abstract

**`node-red-contrib-sonos-plus`** is a set of [Node-RED](https://nodered.org/) nodes to control [SONOS-Player](https://www.sonos.com/) in your local network.

Works well with [Home Assistant](https://www.home-assistant.io/).

> This package is in no way connected to or supported by [Sonos Inc.](https://www.sonos.com/de-de/impressum)

Highlights

- Play your track, album, playlist, station from Spotify, Napster, Amazon, Deezer and other music content provider.

- _My Sonos_, _Music Library_ (NAS shares), _SONOS-Playlists_ and _SONOS-Queue_ are supported.

- Control your player: play, stop, pause - modify the _SONOS-Queue_.

- Change player setting such as volume, mute state, alarms, loudness, treble, bass, the LED and more.

- Group players by using their _SONOS-Playernames_

- Group commands automatically address the coordinator in that group

- DNS names are supported in config node (ipv4 address should still work)

The picture above is a demonstrator based on [dashboard](https://flows.nodered.org/node/node-red-dashboard) and [sonos-plus](https://flows.nodered.org/node/node-red-contrib-sonos-plus).

## Quickstart

> Have a look at the examples provided with this package: Node-RED, menu import, examples, sonos-plus, 00 quickstart

### Config Node For Each Player

The preferred option is to enter the DNS name of your _SONOS-Player_. Alternatively you can enter the ipv4 address or search in your local network for available _SONOS-Player_ (ports should be open) and select one.  It is highly recommended to use **static** addresses to avoid player discovery during flow restart. That means less resources, faster and higher stability.

Further information: [Config node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.3-Config-Node)

### Universal and My Sonos node

This packages treats stand alone _SONOS-Player_ and groups in a similar way. You can use all group commands on a groups but also on stand alone _SONOS-Player_. Group commands are automatically send to the coordinator in that group.

Commands such `group.play`, `group.play.track`, `group.get.playbackstate`, `mysonos.export.item` can be selected in the node dialog (field Commands) or provided in the incoming msg.

States such as on, off, URI, _SONOS_Playername_ ... can be entered in the node dialog (field State) or provided in the incoming message.

For incoming messages:

- `msg.topic` holds the command
- `msg.payload` holds the "state/message" like on/off, uri, ...

Further information about [Universal node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.1-Universal-Node) or [My Sonos node](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/A.2-My Sonos-Node)

### Get a List of Players

<img src= https://user-images.githubusercontent.com/17273119/150776726-2d7d38eb-31e1-4011-a9ad-10a29cccbe46.jpg width="70%" height="70%"/>

- Wire an inject node together with universal node and a debug node.
- Open the universal node and
  - edit field config node
    - Name: Give a speaking name to the config node - here 'your_player_dns'
    - Player address: Enter a DNS name or ipv4 address (you can push the search button to select from list)
    - Add the config node (Add button)
  - As Topic select 'household.get.groups

### Play TuneIn Station

<img src= https://user-images.githubusercontent.com/17273119/128666149-ef9a4ee3-d7ea-479c-8076-cf145c8351ec.png width="45%" height="45%"/>

- Wire an inject node together with universal node.
- Open the universal node and
  - Select the config node from above example (your_player_dns)
  - As Topic select 'group.play.tunein'
  - As payload enter 's24896' - Done!

### Play _SONOS-Queue_

<img src= https://user-images.githubusercontent.com/17273119/150778334-b5065620-0eb0-40d8-a85b-f4ff458f5790.jpg  width="45%" height="45%"/>

- Wire an inject node together with universal node.
- Open the universal node and
  - Select the config node from above example (your_player_dns)
  - As topic select 'group.play.queue'

### Group 3 Player

<img src= https://user-images.githubusercontent.com/17273119/150776308-37a8f99d-2c5e-4f16-9606-1e3cf4ce6696.jpg width="45%" height="45%"/>)

Assuming you own 3 _SONOS-Player_ named "SonosKueche", "SonosBad" and "SonosWohnzimmer" and the config node "your_player_dns" uses any of them. You can group them all with "SonosKueche" as coordinator with the following flow.

- Wire an inject node together with universal node.
- Open the universal node and
  - Select the config node from above example (your_player_dns)
  - As topic select household.create.group
  - As payload use the real _SONOS-Playernames_ (look up in your _SONOS-App_) - here SonosKueche,SonosWohnzimmer,SonosBad

Please notice: There is no blank after the comma!

### Play Album From _Music Library_

<img src= https://user-images.githubusercontent.com/17273119/150776018-a7258bf6-21d0-462c-923d-a62ccb03d57a.jpg width="45%" height="45%"/>)

Assuming that you _Music Library_ is already set up and available at your _SONOS-App_.

- Wire an inject node together with universal node.
- Open the universal node and
  - Select the config node from above example (your_player_dns)
  - As topic select group.play.library.artist
  - As payload enter a valid artist name in your _SONOS-Music-Library_

## Recommendations

- Read the [SONOS Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/C.-SONOS-Concept) to understand:
  - That group.* commands are automatically send to the group coordinator
  - The difference between the _SONOS-Queue_ and stations.  
  - The advantages to use "My Sonos" (stations, playlists, albums, songs)
  - The differences between a _SONOS-Player_ DNS name, ipv4 address, _SONOS-Playername_ and configuration node name
- Use DNS names in the configuration node and assign a static ip address (at your router) to your _SONOS-Player_
- Use the _SONOS-App_ and "store" your music (playlists, album, tracks, ...) in **My Sonos**. That enables you to easily activate and use them. It works for many _Music Service_s (Spotify, Napster, TuneIn, Apple, ...)
- Use the standard "catch node" to catch all errors and warnings and get notified e. g. via email
- In case of any error set log level to "debug" in settings.js to get more detailed information

## Definitions & Values

WordToBeExplained    |Meaning
:------------------ |:---------
_SONOS-Playername_  |The _SONOS-Playername_ being shown in the app, e. g. Küche. Don't Mix it up with the SONOS config node name.
_SONOS-Queue_       |The one and only (per player) SONOS queue.
_SONOS-Playlist_    |A playlist, created inside the SONOS system. Is available on all player in household. _SONOS-Playlists_ are sometimes called "Saved Queue" as that is their most important use case. They are automatically visible in My Sonos under category Playlists.
_Music Library_     |The build in _Music Library_ - usually located on one or more NAS server_
_My Sonos_          |The "My Sonos" favorites - see _SONOS-App_, tab with star shape. Has categories Recently Played, Albums, Audiobooks, Playlists, Podcasts, Shows, Songs, Stations, , ...
_SONOS-App_         | The official SONOS App for Android or Iphone
coordinator         |In every group (also when stand alone) there is exactly one coordinator
joiner              |All non-coordinators in a group. There are none in a group with 1 player (stand alone player)
stereopair          |Two players bind together - each for left/right channel. They act as one player (the other ones name is hidden)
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
