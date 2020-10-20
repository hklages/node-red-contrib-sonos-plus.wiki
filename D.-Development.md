## Player addressing

Player may be identified by

- SONOS player name (aka room, zone) - you can edit it
- ip address - you can define in your local network
- serial number (build from mac address).  
- mac address
- _UUID_ (build from mac address and port with leading 0)
- the packagen config name (which points to IP adress or serial number)

SONOS player name | Bad                      | Wohnzimmer               | Küche
:---------------- | :----------------------  | :----------------------  | :------------------------
config nam        | bath                     | living                   | kitchen
ip address        | 192.168.178.35           | 192.168.178.36           | 192.168.178.37
serial number     | 00-0E-58-FE-3A-EA:5      | 94-9F-3E-C1-3B-99:8      | 5C-AA-FD-00-22-36:1
mac address       | 00:0E:58:FE:3A:EA        | 94:9F:3E:C1:3B:99        | 5C:AA:FD:00:22:36
_UUID_            | RINCON_000E58FE3AEA01400 | RINCON_949F3EC13B9901400 | RINCON_5CAAFD00223601400
type              | Play:3                   | Beam                     | Play:5

There is one more player named  "A E.r_k-er:1" (config name Wintergarden) - but that one is usually off and for testing.

The so-called baseUrl is built from ip-address and port: <http://192.168.178.37:1400>

## CurrentURI: Queue, streams, lines, and joined

CurrentURI is usually set via SetAVTransportURI.

Type         | CurrentUri
:----------  | :------------------------------
_SONOS-Queue_| x-rincon-queue:${uuid}#0
TV           | x-sonos-htastream:${uuid}:spdif
Line in      | x-rincon-stream:${UUID}
stream       | x-sonosapi-radio:*
stream       | x-sonosapi-stream:*
stream       | x-rincon-mp3radio:*
stream (app) | x-sonos-vli:*
joined       | x-rincon:${UUID of coordinator}

TV and line are only available on specific player.

## 1. LINES: Activate Line In / TV and play

n-r-c-s-p: Control Player `activate_avtransport`

node-sonos: `setAVTransportURI`

- Line In Play5: `x-rincon-stream:${uuid}`
- TV in Beam (also working for Playbar): `x-sonos-htastream:${uuid}:spdif`

## 2. STREAMS: Play a Radio Station

n-r-c-s-p: Using "My Sonos" / "Universal". Works for TuneIn, AmazonPrime, Apple, Deezer, Napster, ...

`play.export` uses node-sonos `setAVTransportURI`.

### TuneIn id

n-r-c-s-p: Universal `play.tunein`

node-sonos: `playTuneinRadio` - generating metadata and using `setAVTransportURI`

TuneIn Radio id is a string with leading digits e. g. s24896.

How to get id: Either play station and use Get Status `get_mediainfo`, property CurrentURI or
add station to My Sonos and use Manage Radio `get_mysonos`, property radioId.

## Simple http

n-r-c-s-p: Manage Radio `play_httpradio`

node-sonos: `setAVTransportURI`

- <http://live.radioarabella.de/stream?ref=radioarabella.de>
- <http://www.fritz.de/live.m3u>
- <http://br-br1-obb.cast.addradio.de/br/br1/obb/mp3/128/stream.mp3>
- <http://br-br1-schwaben.cast.addradio.de/br/br1/schwaben/mp3/128/stream.mp3>
- <http://br-br1-nbopf.cast.addradio.de/br/br1/nbopf/mp3/128/stream.mp3>
- <http://br-br1-franken.cast.addradio.de/br/br1/franken/mp3/128/stream.mp3>
- <http://br-br1-mainfranken.cast.addradio.de/br/br1/mainfranken/mp3/128/stream.mp3>
- <http://br-br2-nord.cast.addradio.de/br/br2/nord/mp3/128/stream.mp3>
- <http://br-br2-sued.cast.addradio.de/br/br2/sued/mp3/128/stream.mp3>
- <http://br-br3-live.cast.addradio.de/br/br3/live/mp3/128/stream.mp3>
- <http://br-b5aktuell-live.cast.addradio.de/br/b5aktuell/live/mp3/128/stream.mp3>
- <http://br-b5plus-live.cast.addradio.de/br/b5plus/live/mp3/128/stream.mp3>
- <http://br-bayernplus-live.cast.addradio.de/br/bayernplus/live/mp3/128/stream.mp3>
- <http://br-puls-live.cast.addradio.de/br/puls/live/mp3/128/stream.mp3>

## Full uri

n-r-c-s-p: Control Player `activate_avtransport`
node-sonos: `setAVTransportURI`

- TuneIn `x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`
- Amazon `x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`
- Internet `x-rincon-mp3radio://http://www.fritz.de/live.m3u`
- Internet `x-rincon-mp3radio://http://live.radioarabella.de/stream?ref=radioarabella.de`

Both, the first and last activates Radio Arabella.

Caution: Part of the amazon string is masked with ***.

***

## 3. _SONOS-Queue_: Insert a playlist, album, song and activate/play

### Insert Playlist

Using "My Sonos" - export.item and "Univeral" nodes play.export are the recommended ways to insert songs into the _SONOS-Queue_.

Music Library and _SONOS-Playlist_ can be inserted without adding them to My Sonos.

#### Music Library (recommended to use My Sonos)

n-r-c-s-p: Manage Queue `insert_musiclibrary_playlist`

node-sonos: `queue`

`x-file-cifs://nas2019/Multimedia/Music/MyMusic/Playlists/ML10CC.wpl`

#### _SONOS-Playlist_

n-r-c-s-p: Manage Queue `insert_sonos_playlist`

node-sonos: `queue`

`file:///jffs/settings/savedqueues.rsq#8`

### Insert a Song/Album into _SONOS-Queue_

#### http

n-r-c-s-p: Manage Queue `insert_uri`

node-sonos: `queue`

- song `https://archive.org/download/testmp3testfile/mpthreetest.mp3`

#### Music Library

n-r-c-s-p: Manage Queue `insert_uri`
node-sonos: `queue`

- song `x-file-cifs://nas2019/Multimedia/Music/MyMusic/Rihanna/Diamonds/Rihanna%20-%20Diamonds.mp3`
- album `x-rincon-playlist:RINCON_000E58FE3AEA01400#A:ALBUM/Diamond%20Life`

### Activate Queue(must not be empty) and play first song

n-r-c-s-p: Manage Queue `activate_queue`

node-sonos: `selectQueue` (-> setAVTransportURI with `x-rincon-queue:RINCON_5CAAFD00223601400#0`)

> Hint: the digit sequence is built from mac address and port 01400

## 5. Further information

node-sonos:

- `setAVTransportURI` uses `avTransportService().SetAVTransportURI` with generated metadata
- `queue` uses uses `avTransportService().AddURIToQueue` with generated metadata
