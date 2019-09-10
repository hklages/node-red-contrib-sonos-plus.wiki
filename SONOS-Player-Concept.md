## ![#3388FF](https://placehold.it/18/3388FF?text=+) SONOS PLAYER, MODES, MUSIC SERVICES
**SONOS player** (Play One, Play:1, Play:3, Play:5, Playbase, Playbar, ...)  may either play  
* continuously from a **stream** usually a station (also named radio, radio station)
* song by song (also named tracks) from the **SONOS queue** (an ordered list of songs). 
* content via **line-in** at some players (Play:5, playbar, ...)

As sources for the first two types, there are 
* **Music libraries**, a collection of songs, usually hosted on a NAS server or PC in the network. Music libraries have to be set up in the SONOS APP with "manage music libraries".   

* so-called **music services** like TuneIn, Amazon, Spotify, Deezer, etc. Music services have to be added in the SONOS APP except the build in service TuneIn.

* other sources like music on the smartphone. 

### STREAMS (STATIONS, RADIOS)
A stream is typically chosen from TuneIn or Spotify, Amazon, etc but you can also provide the uri resource.  When chosen it starts to play. **TuneIn radio id** is the radio identifier. It usually looks like "s24896" - leading "s" and digits.

### THE SONOS QUEUE
The SONOS queue can be filled by inserting songs from a playlist, album or even by inserting songs step by step. Only a non-empty SONOS queue can be activated (that starts playing). There are two modes: normal and shuffle. Shuffle will reorder the songs in the queue in random order. There are commands to flush the queue, reorder the sequence, delete ranges, play a song at a specific position, save as playlist, ...

## ![#3388FF](https://placehold.it/18/3388FF?text=+) Playlists 
There are different types of playlists: 
- **SONOS playlists** can easily be created, modified, stored, renamed, deleted, songs reordered or replaced with the SONOS APP (e. g. save current queue). SONOS playlists are stored within the SONOS system. Their file name is something like `file:///jffs/settings/savedqueues.rsq#28`

- playlists from other music services. These can not be modified in the SONOS App. Some services provide their own tools to create and modify playlists. 

Hint: Don't mix up SONOS playlists with the SONOS queue. 
Hint: Don't mix up SONOS playlists with My Sonos.  

## ![#3388FF](https://placehold.it/18/3388FF?text=+) MY SONOS
**My Sonos** contains shortcuts to different sources and groups them
* Stations: Usually from TuneIn but also from Music Services
* Playlists: SONOS playlist, created by yourself but also predefined from music services, libraries
* Albums: From music services or music libraries
* Songs: From music services or music libraries

## ![#3388FF](https://placehold.it/18/3388FF?text=+) GROUPING (ZONE) SONOS PLAYER
SONOS players may be **grouped** together (forming a **Zone**) to play the same song/stream in synch. In each group, there is exactly one **leading player**. Several commands (play, stop, activate queue, radio, .. )  will impact all group members when having been send to the leading player. Other commands are only SONOS player specific e. g. mute, volume, ...

## ![#3388FF](https://placehold.it/18/3388FF?text=+) URI'S EXAMPLES
Parts of the uri are masked with ***. 

Station - TuneIn<br/>
`x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`

Station - Amazon Prime<br/>
`x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`

Playlist - Music Library (imported)<br>
`x-file-cifs://192.168.178.20/MultiMedia/Music/My%20Music/TestPl.m3u`

Playlist - Sonos<br/>
`file:///jffs/settings/savedqueues.rsq#5`

Playlist - Amazon Prime, standard<br/>
`x-rincon-cpcontainer:1006206ccatalog%2fplaylists%2f***%2f%23prime_playlist?sid=201&flags=8300&sn=14`

Playlist - Amazon prime, created<br/>
`x-rincon-cpcontainer:1006206clibrary%2fplaylists%2f***2%2f%23library_playlist?sid=201&flags=8300&sn=14`

Album - Amazon Prime<br/>
`x-rincon-cpcontainer:1004206ccatalog%2falbums%2f***%2f%23album_desc?sid=201&flags=8300&sn=14`

Album - Mucic Library<br/>
`x-rincon-playlist:RINCON_000E58FE3AEA01400#A:ALBUM/Ancient%20Heart`

Song - Music Library<br/>
`x-file-cifs://192.168.178.20/MultiMedia/Music/My%20Music/Queen/Night%20at%20Opera/Queen%20-%20'39.mp3"`

Song - Amazon Prime<br/>
`x-sonosapi-hls-static:catalog%2ftracks%2f***%2f%3fplaylistAsin%3d***%26playlistType%3dprimePlaylist?sid=201&flags=0&sn=14`


