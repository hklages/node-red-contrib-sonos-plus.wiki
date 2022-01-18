## Understanding the Examples

To better understand the example flows, here is some information about my current installation:

### Players

_SONOS-Playername_|Bad                      |Wohnzimmer               |Küche
:---------------- |:----------------------  |:----------------------  |:------------------------
config name       |bath                     |living, yourTVplayer     |kitchen, yourplayer
ip address        |192.168.178.35           |192.168.178.36           |192.168.178.37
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

![universal-general](https://user-images.githubusercontent.com/17273119/128664146-d748b259-10da-4db9-8587-f7eff20a5aeb.png)

Can be imported in Node-RED, Import, Examples, universal-general.

### Universal Node - Queue

![universal-queue](https://user-images.githubusercontent.com/17273119/128664189-a0430135-2a32-4e17-b55a-0935337fa60f.png)

Can be imported in Node-RED, Import, Examples, universal-queue.

### My Sonos Node

![mysonos](https://user-images.githubusercontent.com/17273119/128664214-fc54851b-f2aa-4be4-9ef1-70df892539a1.png)

Can be imported in Node-RED, Import, Examples, mysonos.

## Examples - complex

Can be imported in Node-RED, Import, Examples, complex.

- Example 00 Quickstart Examples
- Example 01  Play a (Music Library, Amazon) playlist using My Sonos
- Example 02A: Home Assistant Integration Commands
- Example 02B: Home Assistant Integration - Events
- Example 03: Replace _SONOS-Queue_ without playing
- Example 04: Line in Play:5 / TV Beam or Playbar
- Example 05: Play Playlist from Music Library in My Sonos
- Example 06: Set a morning station but dont play right now

- Example 08: Group snapshot with save queue
- Example 09 Household snapshot and grouping
- Example 10 Create one single group with all players

![complex-examples](https://user-images.githubusercontent.com/17273119/128664916-a287b33e-b747-48dd-ab91-0c77e107d16d.png)
