# Overview Version 4.0.0

There are 2 nodes apart from the configuration node:  
- **Universal**node, providing household, groups and player related commands.
- **My Sonos** node, providing My Sonos and Music library related commands. 

The old nodes "Control Player", "Get Status", "Manage Queue", "Manage Radio" are depreciated. 

I recommend to use the SONOS app and "store" your music (playlists, album, tracks, ...) in My Sonos and control the player with "Universal Node" in combination with "My Sonos" node. That works for many Musik services. 

"Universal" node acts now in group mode. All commands with prefix `group.` are redirected to the coordinator in the group. In a standalone group the "coordinator" is the only member - in all other groups there are one or more "joiner".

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
