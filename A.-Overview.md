# Nodes, commands, properties and My Sonos

Now there are only three nodes:  
- **Config** node, providing the serial number and ip address of a SONOS player
- **Universal** node, providing household, groups and player related commands.
- **My Sonos** node, providing My Sonos and Music library related commands. 

The old nodes "Control Player", "Get Status", "Manage Queue", "Manage Radio" are depreciated and will be removed soon.

## Config Node
You can search in your local network for available SONOS players.
 
Entering a valid, static ip address avoids player discovery during flow restart. That means less resources and higher stability.

## Universal and My Sonos Node

Commands can be selected in the node or provided in the incoming msg - `msg.topic`. Commands are for instance: `group.play`, `group.play.track`, `group.get.playbackstate`.

All group commands (prefix group.) act on the coordinator of the according group. You can use the group command also for stand alone player (coordinator is the only member of that group). As default the config node provides the player. You can override that with `msg.playerName`

The new **default mode** for the incoming message is: 
- `msg.topic` holds the command
- `msg.payload` holds the "state/message" like on/off, uri, ...

## My Sonos
I recommend to use the SONOS app and "store" your music (playlists, album, tracks, ...) in **My Sonos** and control the player with "Universal Node" in combination with "My Sonos" node. That works for many Musik services. 

## Understanding the examples
To better understand the flows, here is some information about my current installation:<br/>

**Players**
| SONOS player name | config node name | type |
| :---------------- | :--------------: | ---: |
| Küche | coordinator | Play:5 |
| Wohnzimmer | living | Beam |
| Bad | bath | Play:3 |
| variable | variable | Play:1 |

Usually, Küche, Wohnzimmer, Bad are grouped with coordinator is Küche. Variable is stand alone.

The **music library** is hosted on a NAS system. 

**My Sonos** Playlists: 
- Spotify: Daily Mix 2, GloomySunday
- Amazon: Best of Prime Music, Neu in Prime Music
- Napster: 20 Jahre Napster
- Music Library: MLAdele, ML10CC
- Sonos: SonosDido, SonosMix<br/>

**My Sonos** Stations: 
- TuneIn: Radio Arabella, B5, Bayern 3, hr 3, NDR 2, NonStopOldies, SWR3
- Amazon: Best of Lovesongs, Pop-Hits, Entspannter Pop, Gute-Laune-Pop
- Radioplayer: 1A Fitness Hits

**My Sonos Album**
- Spotify: Daily Mix, Adele
- Amazon: Thriller, HERZ KRAFT WERKE
- Music library: Diamond Life

**My Sonos Tracks**
- Spotify: Angi
- Napster: Dust in the Wind
- Amazon: Blowin' in the Wind

Sonos Playlists
- backup

