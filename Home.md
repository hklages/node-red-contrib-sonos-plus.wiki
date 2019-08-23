## RECOMMENDATIONS
1. Assign a static IP address (in your router) to your SONOS player and use that in the configuration node
2. For all SONOS queue related commands (next_song, previous_song, activate_queue please check that the SONOS queue is not empty
3. Use My Sonos to store your favorite SONOS playlists and stations


***


## HINTS
* For grouping, use the "get_basics" command in node "Get Status" to find out the name of the leading player. The name is in payload.sonosName


***

## HOW TO

### Group SONOS player
1. Inject payload `get_basics` to the "get status" node of the "lead player". Outgoing message provides its `sonosName`. 
2. Inject payload `join_group` and the received name as topic to the "control player" node of the joining SONOS player node.

### more coming

***

## SONOS PLAYER CONCEPT

**SONOS Player** may either(!) play a **stream** (continuously playing) from **radio stations** or **songs** (also named tracks) from the **SONOS queue** (an ordered list of songs). 

As sources for both types, there are **Music Libraries** and so-called **services** like TuneIn, Amazon, Spotify, Deezer, etc. MusicLibary is a collection of songs, usually hosted on a NAS server or PC in the network. It has to be set up in the SONOS app settings.

Radio station versus SONOS queue:
- A Radio station is typically chosen from TuneIn or Spotify, Amazon, etc but you can also specify the stream resource.  When chosen it starts to play.

- Only a non-empty SONOS queue can be activated. There are two modes: normal and shuffle. The SONOS queue can be filled by inserting songs from a playlist, album or even by inserting songs step by step. There are commands to flush the queue, reorder the sequence, delete ranges, ...    

**TuneIn radio id** is the radio identifier. It usually looks like "s24896" - leading "s" and digits.

**SONOS playlists** can easily be created with the SONOS app (e. g. save current queue) and are stored at SONOS.

**My Sonos** contains shortcuts to different sources and is grouped into Stations, Playlists, Album, Songs and My Music Library. 

SONOS players may be **grouped** together (forming a **Zone**) to play the same song/stream in synch. In each group, there is exactly one **leading player**. Several commands (play, stop, activate queue, radio, .. )  will impact all group members when having been send to the leading player. Other commands are only SONOS player specific e. g. mute, volume, ...

