## RECOMMENDATIONS
1. Assign a static IP address (at your router) to your SONOS player and use that in configuration nodes

2. Use the standard "catch node" to catch all errors and warning and get informed e. g. via email

3. In settings.js file set your log level to "warn". To get more details about inside note processing set it to "debug".

4. Read the SONOS Concepts paragraph to understand the difference between SONOS queue and streams. 

***

## HOW TO

### Group SONOS player
1. Inject payload `get_basics` to the "get status" node of the "lead player". The outgoing message provides its `sonosName`. 
2. Inject payload `join_group` and the received name as a topic to the "control player" node of the joining SONOS player node.

### PLAY YOUR SONGS FROM ANY SOURCE
Use the SONOS app to
1. create your SONOS playlists - you can see them in My sonos, playlists
2. insert them into the queue

The queue can then activated and controlled with node-red-contrib-sonos-plus "manage queue" node. 

### PLAY YOUR FAVORITE RADIO STATION
Use the SONOS app to 
1. add your Radio station to My sonos stations

These stations than can be easily activated with node-red-conrib-sonos-plus "manage radio" node.

## EXAMPLES
[Examples](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/Examples)

## SONOS PLAYER CONCEPT
[SONOS Player Concept](https://github.com/hklages/node-red-contrib-sonos-plus/wiki/SONOS-Player---Concept)

