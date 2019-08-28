## Overview

![example-simple](https://user-images.githubusercontent.com/17273119/63873935-d40c7200-c9c0-11e9-9441-8361a8a19f2f.png)

## Description
### Control Player Node
Remark: In the following example I use 2 config nodes "sonos" and "bad", each for a player.

Sending a message with payload "join_group" to a player will have that player join the group of that player named in the topic. You can figure out the names of your player with node "get status" and command "get_basics". 


### Get Status Node
Remark: In the following example I use 1 config node "sonos".


### Manage Radio

Remark: In the following example I use 1 config node "sonos". "My sonos" should have a Amazon or TuneIn radio station with "NDR" in the title.


## Manage Queue
Remark: In the following example I use 1 config node "sonos". "insert_uri" needs a valid topic - the given one will not work in your environment. Activate_queue needs a non-empty queue. play_song needs a valid number. 
