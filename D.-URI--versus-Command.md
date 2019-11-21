**W O R K`      `IN`       `P R O G R E S S**

Use node "Get Status" and send command `get_mediainfo`. Output is in `msg.payload.CurrentURI`
The mac addresses are: Play:5 "5CAAFD002236", Beam: "949F3EC13B99".

Parts of the uri are masked with ***. 

## 1. Activate Line In / TV and play
nrcsp: Control Player `activate_avtransport`<br/>
node-sonos: `setAVTransportURI`

Line In: `x-rincon-stream:RINCON_5CAAFD00223601400` <br/>
TV in Beam/Playbar: `x-sonos-htastream:RINCON_949F3EC13B9901400:spdif`

## 2. Play Station

### Simple http
nrcsp: Manage Radio `play_httpradio`<br/>
node-sonos: `setAVTransportURI`

* `http://live.radioarabella.de/stream?ref=radioarabella.de`<br/>
* `http://www.fritz.de/live.m3u`
* `http://br-br1-obb.cast.addradio.de/br/br1/obb/mp3/128/stream.mp3`
* `http://br-br1-schwaben.cast.addradio.de/br/br1/schwaben/mp3/128/stream.mp3`
* `http://br-br1-nbopf.cast.addradio.de/br/br1/nbopf/mp3/128/stream.mp3`
* `http://br-br1-franken.cast.addradio.de/br/br1/franken/mp3/128/stream.mp3`
* `http://br-br1-mainfranken.cast.addradio.de/br/br1/mainfranken/mp3/128/stream.mp3`
* `http://br-br2-nord.cast.addradio.de/br/br2/nord/mp3/128/stream.mp3`
* `http://br-br2-sued.cast.addradio.de/br/br2/sued/mp3/128/stream.mp3`
* `http://br-br3-live.cast.addradio.de/br/br3/live/mp3/128/stream.mp3`
* `http://br-b5aktuell-live.cast.addradio.de/br/b5aktuell/live/mp3/128/stream.mp3`
* `http://br-b5plus-live.cast.addradio.de/br/b5plus/live/mp3/128/stream.mp3`
* `http://br-bayernplus-live.cast.addradio.de/br/bayernplus/live/mp3/128/stream.mp3`
* `http://br-puls-live.cast.addradio.de/br/puls/live/mp3/128/stream.mp3`


### Full uri
nrcsp: Control Player `activate_avtransport`<br/>
node-sonos: `setAVTransportURI`

- TuneIn `x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`<br/>
- Amazon `x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`<br/>
- Internet `x-rincon-mp3radio://http://www.fritz.de/live.m3u`
- Internet `x-rincon-mp3radio://http://live.radioarabella.de/stream?ref=radioarabella.de`

***

## 3. Insert a full Playlist into SONOS Queue

### Spotify
nrcsp: Manage queue `insert_spotify`, `insert_spotify_uri`<br/>
node-sonos: `queue`

`x-rincon-cpcontainer:1006206cspotify%3aplaylist%3a37i9dQZEVXbMDoHDwVN2tF?sid=9&flags=8300&sn=16`

### Amazon Prime
nrcsp: Manage queue `insert_amazonprime_playlist`, `insert_prime_playlisturi`<br/>
node-sonos: `queue` with modified metadata

`x-rincon-cpcontainer:1006206ccatalog%2fplaylists%2fB07W1Z3YMN%2f%23prime_playlist?sid=201&flags=8300&sn=14`

### Music Library
nrcsp: Manage queue `insert_musiclibrary_playlist`<br/>
node-sonos: `queue`

`x-file-cifs://nas2019/MultiMedia/Music/My%20Music/Playlists/ML10CC.wpl`

### Sonos Playlist
nrcsp: Manage queue `insert_sonos_playlist`<br/>
node-sonos: `queue`

`file:///jffs/settings/savedqueues.rsq#8`

## 4. Insert Album or Song into SONOS queue
nrcsp: Manage queue `insert_uri`, `insert_spotify_uri`<br/>
node-sonos: `queue`

### Spotify
nrcsp: Manage queue `insert_spotify_uri`<br/>
node-sonos: `queue`

- song `spotify:track:5AdoS3gS47x40nBNlNmPQ8`
- album `spotify:album:1TSZDcvlPtAnekTaItI3qO`
- special `spotify:artistTopTracks:1dfeR4HaWDbWqFHLkxsg1d`

### Amazon Prime
nrcsp: not implemented

- album `x-rincon-cpcontainer:1004206ccatalog%2falbums%2f***%2f%23album_desc?sid=201&flags=8300&sn=14`
- song: `x-sonosapi-hls-static:catalog%2ftracks%2fB07GDMFXGB%2f%3fplaylistAsin%3dB07W1Z3YMN%26playlistType%3dprimePlaylist?sid=201&flags=0&sn=14`

### Music Library
nrcsp: not implemented
- `x-rincon-playlist:RINCON_000E58FE3AEA01400#A:ALBUM/Ancient%20Heart`
- `x-file-cifs://192.168.178.20/MultiMedia/Music/My%20Music/Queen/Night%20at%20Opera/Queen%20-%20'39.mp3"`

## 5. Activate Queue and play first song (must not be empty)
nrcsp: Manage Queue `activate_queue`<br/>
node-sonos: `selectQueue` (-> setAVTransportURI with `x-rincon-queue:RINCON_5CAAFD00223601400#0`)

***

## 6. Grouped
nrcsp: Control Player `join_group`, `leave_group`<br/>
node-sonos: `joinGroup`, `leaveGroup`

Play:5 is leader, Beam is a member. Following sequence is from Beam: <br/>
`x-rincon:RINCON_5CAAFD00223601400`

