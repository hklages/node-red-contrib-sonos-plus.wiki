# Overview

There are 6 nodes apart from the configuration node:  
- **Universal**, providing group commands, can use SONOS player names. This node will replace the "Manage Queue", "Manage Radio", "Get Status" node and take over many commands form "Control Player". 
- Control Player, providing the basic commands like play, stop, mute, ... 
- Get Status, providing information about the status in general
- My Sonos, handling all "My Sonos" (see the tab in SONOS App) commands
- Manage Queue, providing SONOS queue related commands
- Manage Radio, providing commands to play streams, radio stations. 

My suggestion is to "store" your music (playlists, album, tracks, ...)  in My Sonos and control the player with Universal Node in combination with My Sonos node. That works for many Musik services. s
Currently, not all functionality is available but it will be in 2020-05/2020-06.

You can find details in the subpages of this Wiki page. 

## Player and My Sonos
To better understand the flows, here is some information about my current installation:<br/>

Players: Küche (configNode name coordinator, Play:5), Wohnzimmer (living, Beam), Bad (bath, Play:3), variable (variable, Play:1)
Usually, Küche, Wohnzimmer, Bad are grouped and coordinator is Küche.

The music library is hosted on a NAS system. 

My Sonos Playlists: 
- Spotify: Daily Mix 2, GloomySunday
- Amazon: Best of Prime Music, Neu in Prime Music
- Napster: 20 Jahre Napster
- Music Library: MLAdele, ML10CC
- Sonos: SonosDido, SonosMix<br/>

My Sonos Stations: 
- TuneIn: Radio Arabella, B5, Bayern 3, hr 3, NDR 2, NonStopOldies, SWR3
- Amazon: Best of Lovesongs, Pop-Hits, Entspannter Pop, Gute-Laune-Pop
- Radioplayer: 1A Fitness Hits

My Sonos Album
- Spotify: Daily Mix, Adele
- Amazon: Thriller, HERZ KRAFT WERKE
- Music library: Diamond Life

My Sonos Tracks
- Spotify: Angi
- Napster: Dust in the Wind
- Amazon: Blowin' in the Wind
