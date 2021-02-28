## Create a config node

The configuration node enables you to associate a label (the config node name) with a specific SONOS player in your local network. That makes it easier for you to reuse this SONOS player in Universal/My Sonos nodes.

* Enter a name - such as 'kitchen' for this config node (must field)
* Push the search icon to get a list of all available SONOS player in your network
* Select your player - the ip number will be automatically entered into the field
* There is also the option to use the serial number but that's not recommended.

>Recommendation: Define a config node for only one player (the one which is always connected to power and network) and use msg.playerName to select a specific player.

<img src= https://user-images.githubusercontent.com/17273119/109421899-891a5300-79d9-11eb-8469-0bdec99ee629.png width="45%" height="45%"/>

## Q&A

Q: Why don't you use player discovery at every Universal node  / My Sonos node instance during flow restart/deploy?

A: Discovery takes time and uses resources. In case of 'too many' nodes there is an overload. So doing the discover once in the config node avoids this.

Q: Why don't you use player discovery at the Universal node / My Sonos when message arrives?

A: Discovery takes time and decreases performance.

Q: Why don't you use a config node at all? Wouldn't it be better to enter the ip address in any node?

A: In case of change (new ip address) you have to edit all nodes.

