## Understanding the Examples

To better understand the example flows, here is some information about my current installation:

### Players

_SONOS-Playername_|SonosBad                 |SonosWohnzimmer          |SonosKueche
:---------------- |:----------------------  |:----------------------  |:------------------------
config name       |bath_dns                 |your_tvplayer_dns        |your_player
DNS name          |sonosplay3               |sonosbeam                |sonosplay5
ip address        |192.168.178.52           |192.168.178.53           |192.168.178.51
serial number     |00-0E-58-FE-3A-EA:5      |94-9F-3E-C1-3B-99:8      |5C-AA-FD-00-22-36:1
mac address       |00:0E:58:FE:3A:EA        |94:9F:3E:C1:3B:99        |5C:AA:FD:00:22:36
_UUID_            |RINCON_000E58FE3AEA01400 |RINCON_949F3EC13B9901400 |RINCON_5CAAFD00223601400
type              |Play:3                   |Beam                     |Play:5

Usually, Küche, Wohnzimmer, Bad are grouped and coordinator is Küche. There is another player with name A E.r_k-er:1 for testing.

### SONOS Playlists

I don't use SONOS playlists - except for the snap command and testing. The playlist automatically show up in My Sonos under category Playlists.

- TestSonosPl
- Backup

### Music Library

The _Music-Library_ is hosted on a NAS system with address '//hkNas/Multimedia/Music/MyMusic/'. The directory structure (directory levels) is: artist - album - track

There are only a few playlists and about 2.500 tracks.

Playlists:

- MLAdele
- ML10CC
- MLDireStraits
- BestEver
- MLMyBestOf

Albums (selection - for testing search string)

- 19
- A Girl Like Me
- Genesis 1976-1982

Artists
- Beatles

### My Sonos

All items - except SONOS Playlists - have to be added manually.

#### Playlists (selection)

(Currently no subscription for Napster, Spotify - but for Amazon Prime)

- Spotify: Daily Mix 2, GloomySunday
- Amazon: Best of Prime Music, Blowin in the Wind
- Napster: 20 Jahre Napster
- _Music-Library_: MLAdele, ML10CC, MLDireStraits (imported)
- SONOS-Playlists: SonosMix (automatically show up)

#### Stations (selection)

- TuneIn: Radio Arabella, B5, Bayern 3, KEXP, hr 3, NDR 2
- Amazon: Best Of Lovesongs, Pop-Hits, Entspannter Pop, Gute-Laune-Pop, Best of Charts
- Radioplayer: 1A Fitness Hits

#### Album (selection)

- Spotify: 25, x (Deluxe Edition)
- Amazon: Thriller, 1. HERZ KRAFT WERKE
- _Music-Library_: Diamond Life

#### Tracks

- _Music-Library_: Angi
- Napster: Dust in the Wind
- Amazon: Blowin' in the Wind

## Examples

### Universal Node - General

![universal-general](https://user-images.githubusercontent.com/17273119/150777519-8db3dfd6-039e-477f-8330-4640190c812d.jpg)

Can be imported in Node-RED, Import, Examples, universal-general.

### Universal Node - Queue

![universal-queue](https://user-images.githubusercontent.com/17273119/150777584-e0514608-44e3-43cf-a6e9-6697bc696f29.jpg)

Can be imported in Node-RED, Import, Examples, universal-queue.

### My Sonos Node

![mysonos](https://user-images.githubusercontent.com/17273119/150777764-a40061fb-e09a-44f2-ae9e-c57ec4cae794.jpg)

Can be imported in Node-RED, Import, Examples, mysonos.

## Examples - complex

Can be imported in Node-RED, Import, Examples

![examples](https://user-images.githubusercontent.com/17273119/150777886-8b3ad599-ae6f-4ad8-9800-bf1ac3a4c01d.jpg)