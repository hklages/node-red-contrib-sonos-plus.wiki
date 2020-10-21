## 1. Player Addressing

Player may be identified by

- SONOS-Playername (aka room, zone) - you can edit it in the SONOS app
- ip address - you can define in your local network (static address)
- serial number (build from mac address).  
- mac address
- UUID (build from mac address and port with leading 0)
- the config name (which points to IP address or serial number)

SONOS-Playername  |Bad                      |Wohnzimmer              |Küche
:---------------- |:----------------------  |:---------------------- |:------------------------
config name       |bath                     |living                  |kitchen
ip address        |192.168.178.35           |192.168.178.36          |192.168.178.37
serial number     |00-0E-58-FE-3A-EA:5      |94-9F-3E-C1-3B-99:8     |5C-AA-FD-00-22-36:1
mac address       |00:0E:58:FE:3A:EA        |94:9F:3E:C1:3B:99       |5C:AA:FD:00:22:36
UUID              |RINCON_000E58FE3AEA01400 |RINCON_949F3EC13B9901400|RINCON_5CAAFD00223601400
type              |Play:3                   |Beam                    |Play:5

There is one more player named  "A E.r_k-er:1" (config name Wintergarden) - but that one is usually off and for testing.

UUID = `RINCON_${macAddressDigitsOnly}0${port}`

baseUrl is is `http://${ipaddress}:${port}`

## 2. TransportURI

player.play.streamhttp - node-sonos: `setAVTransportURI`

Type                  | TransportURI prefix
:-------------------- |:------------------------------
joiner                |x-rincon:${UUID of coordinator}
SONOS-Queue           |x-rincon-queue:${UUID}#0
SONOS-Playlist        |file:///jffs/settings/savedqueues.rsq#
TV                    |x-sonos-htastream:${UUID}:spdif
Line in               |x-rincon-stream:${UUID}
Music Library         |x-file-cifs:*
Music Library Album   |x-rincon-playlist:${UUID}#A:ALBUM*
stream, Amazon station|x-sonosapi-radio:*
stream, TuneIn        |x-sonosapi-stream:*
stream                |x-rincon-mp3radio:*
stream (app)          |x-sonos-vli:*
Spotify               |x-sonos-spotify:spotify*
Napster               |x-sonos-http:ondemand*
Napster playlist      |x-rincon-cpcontainer:*
Amazon album/playlist |x-rincon-cpcontainer:*
Spotify album/playlist|x-rincon-cpcontainer:*
Amazon track          |x-sonosapi-hls-static:*

TV and line are only available on specific player.

- TuneIn `x-sonosapi-stream:s42824?sid=254&flags=8224&sn=0`
- Amazon `x-sonosapi-radio:catalog%2fstations%2***%2f%23chunk-***?sid=201&flags=8300&sn=14`
- Internet `x-rincon-mp3radio://http://www.fritz.de/live.m3u`
- Internet `x-rincon-mp3radio://http://live.radioarabella.de/stream?ref=radioarabella.de`


Caution: Part of the amazon string is masked with ***.

More radio stations (are here) - you must add the x-rincon-mp3radio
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

**CurrentURI** is of type TransportURI

## 3. STREAMS: Play a Radio Station

Using "My Sonos" / "Universal". Works for TuneIn, AmazonPrime, Apple, Deezer, Napster, ...

`play.export` uses node-sonos `setAVTransportURI`.

### TuneIn id

Universal `play.tunein`  - node-sonos: `playTuneinRadio` - generating metadata and using `setAVTransportURI`

TuneIn Radio id is a string with leading digits e. g. s24896.

How to get id: Either play station and use `group.get.trackplus` or add station to My Sonos 
and use `mysonos.get.items`.

## 4. SONOS-Queue: Insert a playlist, album, song and activate/play

### Insert Playlist

Using "My Sonos" - export.item and "Univeral" nodes play.export are the recommended ways to insert songs into the _SONOS-Queue_.

Music Library and _SONOS-Playlist_ can be inserted without adding them to My Sonos.

#### Music Library (recommended to use My Sonos)

`library.export.playlist`

node-sonos: `queue`

`x-file-cifs://nas2019/Multimedia/Music/MyMusic/Playlists/ML10CC.wpl`

#### _SONOS-Playlist_

`group.play.queue` - node-sonos: `queue`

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
