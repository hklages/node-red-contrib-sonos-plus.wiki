**W O R K`      `IN`       `P R O G R E S S**

Use node "Get Status" and send command `get_mediainfo`. Output is in `msg.payload.CurrentURI`
The mac addresses are: Play:5 "5CAAFD002236", Beam: "949F3EC13B99".

Parts of the uri are masked with ***. 

## Activate Line In / TV and play
nrcsp: Control Player `activate_avtransport`<br/>
node-sonos: `setAVTransportURI`

Line In: `x-rincon-stream:RINCON_5CAAFD00223601400` <br/>
TV in Beam/Playbar: `x-sonos-htastream:RINCON_949F3EC13B9901400:spdif`


## Activate Queue and play first song (must not be empty)
nrcsp: Manage Queue `activate_queue`<br/>
node-sonos: `selectQueue` (-> setAVTransportURI with `x-rincon-queue:RINCON_5CAAFD00223601400#0`)

## Play Station - full uri
TuneIn / Amazon / html url <br/>
`x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`<br/>
`x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`<br/>
`x-rincon-mp3radio://http://www.fritz.de/live.m3u`


## Play Station - http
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

## Playlist: Amazon Prime
nrcsp: Manage queue `insert_amazonprime_playlist`, `insert_prime_playlisturi`
node-sonos: `queue` with modified metadata

`x-rincon-cpcontainer:1006206ccatalog%2fplaylists%2fB07W1Z3YMN%2f%23prime_playlist?sid=201&flags=8300&sn=14`

## Playlist: Music Library
nrcsp: Manage queue `insert_musiclibrary_playlist`
node-sonos: `queue`

`x-file-cifs://192.168.178.20/MultiMedia/Music/My%20Music/TestPl.m3u`

Sonos<br/>
`file:///jffs/settings/savedqueues.rsq#5`

Amazon Prime, standard<br/>
`x-rincon-cpcontainer:1006206ccatalog%2fplaylists%2f***%2f%23prime_playlist?sid=201&flags=8300&sn=14`

Amazon prime, created<br/>
`x-rincon-cpcontainer:1006206clibrary%2fplaylists%2f***2%2f%23library_playlist?sid=201&flags=8300&sn=14`

## Album
Amazon Prime<br/>
`x-rincon-cpcontainer:1004206ccatalog%2falbums%2f***%2f%23album_desc?sid=201&flags=8300&sn=14`

Music Library<br/>
`x-rincon-playlist:RINCON_000E58FE3AEA01400#A:ALBUM/Ancient%20Heart`

## Song
Music Library<br/>
`x-file-cifs://192.168.178.20/MultiMedia/Music/My%20Music/Queen/Night%20at%20Opera/Queen%20-%20'39.mp3"`



## Grouped
Play:5 is leader, Beam is a member. Following sequence is from Beam: <br/>
`x-rincon:RINCON_5CAAFD00223601400`

***

