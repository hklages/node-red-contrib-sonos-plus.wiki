## RECOMMENDATIONS
1. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes

2. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

3. In settings.js file set your log level to "warn". To get more details about inside note processing set it to "debug".

4. Read the SONOS Concepts paragraph to understand the difference between SONOS queue and streams. 

***

## HOW TO

### Group SONOS player
1. Inject payload `get_basics` to the "get status" node of the "lead player". The outgoing message provides its `sonosName`. 
2. Inject payload `join_group` and the received name as a topic to the "control player" node of the joining SONOS player node.

### PLAY YOUR SONGS FROM ANY SOURCE
Use the SONOS app to
1. create your SONOS playlists - you can see them in My sonos, playlists
2. insert them into the queue

The queue can then activated and controlled with node-red-contrib-sonos-plus "manage queue" node. 

### PLAY YOUR FAVORITE RADIO STATION
Use the SONOS app to 
1. add your Radio station to My sonos stations

These stations than can be easily activated with node-red-conrib-sonos-plus "manage radio" node.

***

## SONOS PLAYER CONCEPT AND GLOSSAR

**SONOS Player** may either(!) play a **stream** (continuously playing) from **radio stations** or **songs** (also named tracks) from the **SONOS queue** (an ordered list of songs). 

As sources for both types, there are **Music Libraries** and so-called **services** like TuneIn, Amazon, Spotify, Deezer, etc. MusicLibary is a collection of songs, usually hosted on a NAS server or PC in the network. It has to be set up in the SONOS app settings.

Radio station versus SONOS queue:
- A Radio station is typically chosen from TuneIn or Spotify, Amazon, etc but you can also specify the stream resource.  When chosen it starts to play.

- Only a non-empty SONOS queue can be activated. There are two modes: normal and shuffle. The SONOS queue can be filled by inserting songs from a playlist, album or even by inserting songs step by step. There are commands to flush the queue, reorder the sequence, delete ranges, ...    

**TuneIn radio id** is the radio identifier. It usually looks like "s24896" - leading "s" and digits.

**SONOS playlists** can easily be created with the SONOS app (e. g. save current queue) and are stored at SONOS.

**My Sonos** contains shortcuts to different sources and is grouped into Stations, Playlists, Album, Songs and My Music Library. 

SONOS players may be **grouped** together (forming a **Zone**) to play the same song/stream in synch. In each group, there is exactly one **leading player**. Several commands (play, stop, activate queue, radio, .. )  will impact all group members when having been send to the leading player. Other commands are only SONOS player specific e. g. mute, volume, ...

