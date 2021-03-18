## Understanding the Examples

To better understand the example flows, here is some information about my current installation:

### Players

_SONOS-Playername_|Bad                      |Wohnzimmer               |Küche
:---------------- |:----------------------  |:----------------------  |:------------------------
config name       |bath                     |living                   |kitchen
ip address        |192.168.178.35           |192.168.178.36           |192.168.178.37
serial number     |00-0E-58-FE-3A-EA:5      |94-9F-3E-C1-3B-99:8      |5C-AA-FD-00-22-36:1
mac address       |00:0E:58:FE:3A:EA        |94:9F:3E:C1:3B:99        |5C:AA:FD:00:22:36
_UUID_            |RINCON_000E58FE3AEA01400 |RINCON_949F3EC13B9901400 |RINCON_5CAAFD00223601400
type              |Play:3                   |Beam                     |Play:5

Usually, Küche, Wohnzimmer, Bad are grouped and coordinator is Küche. There is another player with name A E.r_k-er:1 for testing.

### SONOS Playlists

I don't use SONOS playlists - except for the snap command. The playlist automatically show up in My Sonos under category Playlists.

- SonosMix

### Music-Library

The _Music-Library_ is hosted on a NAS system with address '//nas2019/Multimedia/Music/MyMusic/'. The directory structure (directory levels) is: artist - album.

There are only a few playlists and about 1.000 tracks.

Playlists:

- MLAdele
- ML10CC
- MLDireStraits

Album (selection - for testing search string)

- 19
- A Girl Like Me
- Genesis 1976-1982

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

- TuneIn: Radio Arabella, B5, Bayern 3, KEXP, hr 3, NDR 2, NonStopOldies, SWR3
- Amazon: Best Of Lovesongs, Pop-Hits, Entspannter Pop, Gute-Laune-Pop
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

![universal-general](https://user-images.githubusercontent.com/17273119/111652859-b5223a80-8807-11eb-916c-a85570466d2b.png)

Can be imported in Node-RED, Import, Examples, universal-general.

### Universal Node - Queue

![universal-queue](https://user-images.githubusercontent.com/17273119/111652939-c3705680-8807-11eb-874c-8bf2de6fea40.png)

Can be imported in Node-RED, Import, Examples, universal-queue.

### My Sonos Node

![mysonos](https://user-images.githubusercontent.com/17273119/111652993-d125dc00-8807-11eb-8fd1-6fbf3677ea91.png)

Can be imported in Node-RED, Import, Examples, mysonos.

## Examples - complex

Can be imported in Node-RED, Import, Examples, complex.

### Example 1

Play a radio station output the title, artist. The station is selected from My Sonos via a search string in msg.topic.

### Example 2

Play a playlist. The playlist is selected from My Sonos via a search string in msg.topic.

### Example 3

The queue is being flushed, a new playlist is added. The _SONOS-Queue_ is being activated.

### Example 4

Activate Line in on specific players.

### Example 5

Flushes the queue, selects a_Music-Library_playlist by a search string, queues these songs and activates the _SONOS-Queue_.

### Example 6

Set quietly a station to be played in the morning via players' buttons.

### Example 7

Starts playing a radio station on the coordinator and adds another player to that group.

### Example 8

Saves the current queue, creates a snapshot and stops playing. You can now play podcast, notification.
The second flow restores the previous state (content, queue, playing, ...).

![complex](https://user-images.githubusercontent.com/17273119/111653057-e0a52500-8807-11eb-9468-b575200e090e.png)
