### Control SONOS player

### Play a TuneIn radio station

### Use My Sonos to play any radion station

### Use My Sonos to insert a playlist into the queue
Use the SONOS app to
1. create your SONOS playlists - you can see them in My sonos, playlists
2. insert them into the queue

The queue can then activated and controlled with node-red-contrib-sonos-plus "manage queue" node. 

### activate (play) a queue

### Group SONOS player
1. Inject payload `get_basics` to the "get status" node of the "lead player". The outgoing message provides its `sonosName`. 
2. Inject payload `join_group` and the received name as a topic to the "control player" node of the joining SONOS player node.

### PLAY YOUR FAVORITE RADIO STATION
Use the SONOS app to 
1. add your Radio station to My sonos stations

These stations than can be easily activated with node-red-conrib-sonos-plus "manage radio" node.
