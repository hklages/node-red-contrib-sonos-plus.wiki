![SONOS small](https://user-images.githubusercontent.com/17273119/64473688-1759a400-d16a-11e9-834f-c71a1568ba96.png)

## Recommendations
1. Have a look at the [Examples-simple](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Examples-simple) and  [Examples-complex](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Examples-complex) and read the [SONOS Player Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/SONOS-Player-Concept) to understand 
- the difference between the SONOS queue and stations (= radio, streams).  
- the "My Sonos" favorites (stations, playlists, albums, songs)

2. Use "My Sonos" for stations, playlists, ...

3. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes. If you don't assign an IP address you will receive a warning every time, the IP address is being requested from SONOS player.

4. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

5. In settings.js file set your log level to "warn". To get more details about inside node processing set it to "debug".

## Additional Information
* [Examples-simple](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Examples-simple) Demonstrates the usage of each command

* [Examples-complex](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Examples-complex) Shows some more complex workflows

* [SONOS Player Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/SONOS-Player-Concept) To better understand the overall concept.

## Planned but not committed roadmap
- 2019-08 COMPLETED Update to newest version of dependencies (node-sonos), use My_SONOS to select radio stations, use TuneIn Radio id to select radio stations, improve debugging, logging capabilities, fix join_group, leave_group and get group information
- 2019-09 COMPLETED Insert SONOS playlist into SONOS queue
- 2019-09 COMPLETED Insert Amazon Prime playlist into queue
- 2019-09 COMPLETED Activate line-in
- 2019-09/10 STARTED Notification
- 2019-09/10 Spotify functionality
- 2019-09/10 STARTED More queue handling, playlist handling
- 2020: Merge/cooperate with other SONOS nodeRED packages 

