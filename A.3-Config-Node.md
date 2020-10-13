# Config Node

## Create a config node

The configuration node enables you to associate a label (the config node name) with a specific SONOS player in your local network. That makes it easier for you to reuse this SONOS player in Universal/My Sonos nodes.

* Enter a name - such as 'kitchen' for this config node (must field)
* Push the search icon to get a list of all avaible SONOS player in your network
* Select your player - the serial number will be taken over
* Recommendation is to fill in the IP Address of that player. IP Address overrules the serial number.

Specifying the IP Adress improves performance (during deployment) because it avoids the discovery process (searching in the network for a SONOS player with given serial number). The more nodes you create the more important that is.

>Recommendation: Define a config node for only one player (the one which is always conneted to power and network) and use msg.playerName to select a specifiy player.

<img src= https://user-images.githubusercontent.com/17273119/95673797-3ff17000-0bac-11eb-9d51-05b3d976f868.png width="45%" height="45%"/>

## Q&A

Q: Why don't you use player discovery at every Universal node  / My Sonos node instance during flow restart/deploy?

A: Discovery takes time and uses resources. In case of 'too many' nodes there is an overload. So doing the discover once in the config node avoids this.

Q: Why don't you use player discovery at the Universal node / My Sonos when message arrives?

A: Discovery takes time and decreases performance.

Q: Why do you discover serial number and not ip address?

A: Historical. See planned changes.

Q: Why don't you use a config node at all? Wouldn't it be better to enter the ip address in any node?

A: That would coding much easier but in case of change (new ip address) you have to edit all nodes.

## Planned changes

I consider to change the dialog and remove the serial number. Discovery will then provide the ip address.
Disadvantage: Everyone has to use static ip address (what makes sense)
Advantage: Performance, reliability and easier coding.

Alternative 1-  to be evaluated: Only one single config node for each household (only ip address, or serial, maybe with backup player) and in Universal node/ My Sonos node additional field to specify the player name. For command not requiring a specific player the config player is being used.

That's already now possible: create one config node (name it household) and use msg.playerName to specify the player.

Alternative 2- to be evaluated: Always do a discovery in config node (automatically find ip address)
