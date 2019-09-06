## ![#3388FF](https://placehold.it/18/3388FF?text=+) SONOS PLAYER, STREAM/SONOS QUEUE and SOURCES
**SONOS player** (Play One, Play:1, Play:3, Play:5, Playbase, Playbar, ...)  may either play  
* continuously from a **stream** usually a radio station or 
* song by song (also named tracks) from the **SONOS queue** (an ordered list of songs). 
* content via **line-in** at some players (Play:5, playbar, ...)
* content via bluetooth at some players

As sources for the first two types, there are 
* **Music libraries**, a collection of songs, usually hosted on a NAS server or PC in the network. Music libraries have to be set up in the SONOS app with "manage music libraries".   

* so-called **music services** like TuneIn, Amazon, Spotify, Deezer, etc. Music services have to be added in the SONOS app except the build in service TuneIn.

* other sources like Music on the smartphone. 

### STREAMS (RADIO)
A stream is typically chosen from TuneIn or Spotify, Amazon, etc but you can also provide the uri resource.  When chosen it starts to play. **TuneIn radio id** is the radio identifier. It usually looks like "s24896" - leading "s" and digits.

### THE SONOS QUEUE
The SONOS queue can be filled by inserting songs from a playlist, album or even by inserting songs step by step. Only a non-empty SONOS queue can be activated (that starts playing). There are two modes: normal and shuffle. Shuffle will reorder the songs in the queue in random order. There are commands to flush the queue, reorder the sequence, delete ranges, play a song at a specific position, save as playlist, ...


## ![#3388FF](https://placehold.it/18/3388FF?text=+) SONOS Playlists (created by yourself)
**SONOS playlists** can easily be created, modified, songs reordered or replaced, stored, renamed, deleted, ... within the SONOS app (e. g. save current queue) and are stored with the SONOS system. Their file name is something like `file:///jffs/settings/savedqueues.rsq#28`
Hint: Don't mix up SONOS playlists with the SONOS queue. 
Hint: Not all playlists are SONOS playlists. For instance you can add Amazon Prime playlists to My Sonos and they are different to  SONOS playlists for instance can not be modified.  

&nbsp;

## ![#3388FF](https://placehold.it/18/3388FF?text=+) MY SONOS
**My sonos** contains shortcuts to different sources and is groups them
* Stations: Usually from TuneIn but also from Music Services
* Playlists: SONOS playlist, created by yourself but also predefined from music services, libraries
* Albums: From music services or music libraries
* Songs: From music services or music libraries

&nbsp;

## ![#3388FF](https://placehold.it/18/3388FF?text=+) GROUPING (ZONE) SONOS PLAYER
SONOS players may be **grouped** together (forming a **Zone**) to play the same song/stream in synch. In each group, there is exactly one **leading player**. Several commands (play, stop, activate queue, radio, .. )  will impact all group members when having been send to the leading player. Other commands are only SONOS player specific e. g. mute, volume, ...

