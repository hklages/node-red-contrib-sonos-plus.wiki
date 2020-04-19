## Player
Players may be identified by name (aka room, zone), ip address (may change), mac address, serial number (build from mac address), uuid (build from (mac address and port with leading 0) or name.  

|                | Bad (Play:3)             | Wohnzimmer  (Beam)       | Küche (Play:5)            |
| :------------: | :----------------------  | :----------------------  | :----------------------- |
| ip address     | 192.168.178.35           | 192.168.178.36           | 192.168.178.37           |
| serial number  | 00-0E-58-FE-3A-EA:5      | 94-9F-3E-C1-3B-99:8      | 5C-AA-FD-00-22-36:1      |
| mac address    | 00:0E:58:FE:3A:EA        | 94:9F:3E:C1:3B:99        | 5C:AA:FD:00:22:36        |
| uuid           | RINCON_000E58FE3AEA01400 | RINCON_949F3EC13B9901400 | RINCON_5CAAFD00223601400 |

The so-called baseUrl is built from ip-address and port: http://192.168.178.37:1400

## SONOS Queue, lines, and streams
| Type         | CurrentUri                                       |
| :----------  | :----------------------------------------------- |
| SONOS queue  | x-rincon-queue:RINCON_5CAAFD00223601400#0        |
| TV           | x-sonos-htastream:RINCON_949F3EC13B9901400:spdif |
| Line in      | x-rincon-stream:RINCON_5CAAFD00223601400         |
| stream       | x-sonosapi-radio: *                              |
| stream       | x-sonosapi-stream: *                             |
| stream       | x-rincon-mp3radio: *                             |
| stream (app) | x-sonos-vli: *                                   |

## 1. LINES: Activate Line In / TV and play
n-r-c-s-p: Control Player `activate_avtransport`<br/>
node-sonos: `setAVTransportURI`

- Line In Play5: `x-rincon-stream:RINCON_5CAAFD00223601400` <br/>
- TV in Beam (also working for Playbar): `x-sonos-htastream:RINCON_949F3EC13B9901400:spdif`

> Hint: the digit sequence is built from mac address and port 01400 

## 2. STREAMS: Play a Radio Station
Using "My Sonos" and Manage Radio `play_mysonos` is the recommended way to play a radio station. You dont have to care about commands and uri.<br/><br/>
n-r-c-s-p: My Sonos implemented for: TuneIn, AmazonPrime, http - open: Apple, Deezer, ...<br/>
`play_mysonos` uses node-sonos `setAVTransportURI`.<br/>

### TuneIn id
n-r-c-s-p: Manage Radio `play_tunein`<br/>
node-sonos: `playTuneinRadio` - generating metadata and using `setAVTransportURI`

TuneIn Radio id is a string with leading digits e. g. s24896.<br/>
How to get id: Either play station and use Get Status `get_mediainfo`, property CurrentURI or 
add station to My Sonos and use Manage Radio `get_mysonos`, property radioId.
 

### Simple http
n-r-c-s-p: Manage Radio `play_httpradio`<br/>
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
n-r-c-s-p: Control Player `activate_avtransport`<br/>
node-sonos: `setAVTransportURI`

- TuneIn `x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`<br/>
- Amazon `x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`<br/>
- Internet `x-rincon-mp3radio://http://www.fritz.de/live.m3u`
- Internet `x-rincon-mp3radio://http://live.radioarabella.de/stream?ref=radioarabella.de`

Both, the first and last activates Radio Arabella.<br/>
Caution: Part of the amazon string is masked with ***.

***

## 3. SONOS QUEUE: Insert a playlist, album, song and activate/play

### Insert Playlist
Using "My Sonos" and Manage Queue `insert_*_playlist` are the recommended ways to insert songs into the SONOS queue. 
Music Library and Sonos playlist can be inserted without adding them to My Sonos.<br/>

n-r-c-s-p: My Sonos implemented for AmazonPrime, Spotifiy - open Apple, Deezer, ... <br/><br/>

#### Spotify
n-r-c-s-p: Manage Queue `insert_spotify`, `insert_spotify_uri`<br/>
node-sonos: `queue`

`insert_spotify` extracts from My Sonos the full uri:<br/>
`x-rincon-cpcontainer:1006206cspotify%3aplaylist%3a37i9dQZEVXbMDoHDwVN2tF?sid=9&flags=8300&sn=16` <br/>
and converts it to: `spotify:user:spotify:playlist:37i9dQZEVXbMDoHDwVN2tF`

#### Amazon Prime
n-r-c-s-p: Manage Queue `insert_amazonprime_playlist`, `insert_prime_playlisturi`<br/>
node-sonos: `queue` with modified metadata

`insert_amazonprime_playlist` extracts from My Sonos the full uri:<br/>
`x-rincon-cpcontainer:1006206ccatalog%2fplaylists%2fB07W1Z3YMN%2f%23prime_playlist?sid=201&flags=8300&sn=14`<br/>
and generates new metadata.

#### Music Library
n-r-c-s-p: Manage Queue `insert_musiclibrary_playlist`<br/>
node-sonos: `queue`

`x-file-cifs://nas2019/Multimedia/Music/MyMusic/Playlists/ML10CC.wpl`

#### Sonos Playlist
n-r-c-s-p: Manage Queue `insert_sonos_playlist`<br/>
node-sonos: `queue`

`file:///jffs/settings/savedqueues.rsq#8`

### Insert a Song/Album into SONOS queue

#### http
n-r-c-s-p: Manage Queue `insert_uri`<br/>
node-sonos: `queue`

- song `https://archive.org/download/testmp3testfile/mpthreetest.mp3`

#### Spotify
n-r-c-s-p: Manage Queue `insert_spotify_uri`<br/>
node-sonos: `queue`

- song `spotify:track:5AdoS3gS47x40nBNlNmPQ8`
- album `spotify:album:1TSZDcvlPtAnekTaItI3qO`
- special `spotify:artistTopTracks:1dfeR4HaWDbWqFHLkxsg1d`

#### Amazon Prime
n-r-c-s-p: Manage Queue `insert_uri`<br/>
node-sonos: `queue`

- song `x-sonosapi-hls-static:catalog%2ftracks%2fB07GDMFXGB%2f%3fplaylistAsin%3dB07W1Z3YMN%26playlistType%3dprimePlaylist?sid=201&flags=0&sn=14`
- album (not implemented) `x-rincon-cpcontainer:1004206ccatalog%2falbums%2fB07NW3FSWR%2f%23album_desc?sid=201&flags=8300&sn=14`

#### Music Library
n-r-c-s-p: Manage Queue `insert_uri`<br/>
node-sonos: `queue`

- song `x-file-cifs://nas2019/Multimedia/Music/MyMusic/Rihanna/Diamonds/Rihanna%20-%20Diamonds.mp3`
- album `x-rincon-playlist:RINCON_000E58FE3AEA01400#A:ALBUM/Diamond%20Life`

### Activate Queue(must not be empty) and play first song 
n-r-c-s-p: Manage Queue `activate_queue`<br/>
node-sonos: `selectQueue` (-> setAVTransportURI with `x-rincon-queue:RINCON_5CAAFD00223601400#0`)

> Hint: the digit sequence is built from mac address and port 01400

# 5. Further information
node-sonos: 
- `setAVTransportURI` uses `avTransportService().SetAVTransportURI` with generated metadata
- `queue` uses uses `avTransportService().AddURIToQueue` with generated metadata