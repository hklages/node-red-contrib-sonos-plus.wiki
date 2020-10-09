**UNDER CONSTRUCTION**

### Usage
The configuration node enables you to search player in your local network, take over the the serial number, enter the corresponding ip address and give that combination a label (name). Serial number is only used, if ip address could not be reached.

### Why to use a config node
1. Selecting the config-node is more convenient then entering the ip address or the serial number in all nodes.
2. When changing the ip address you only have to change the config node and all Universal node will use that new ip address


### Q&A
Why not using discovery at the Universal node / My Sonos node during flow restart time? Discovery takes time and if there are many nodes there is an overlad. So doing the discover once in the config node avoids this trouble.

Why not using discovery at the Universal node / My Sonos during first time usage and entering the ip address. 
When you change your network and use a different ip address you have to update all universal nodes. 

Why not using discovery at the Universal node / My Sonos during first time usage and entering the serial number
During flow restart all nodes will do a discovery. Depending on the used number of nodes that will cause issues and player are not discovered

### Planned changes 
I consider to totally avoid the serial number and discover should target only for ip address and enter that automatically. 
Disadvantage: everyone has to use static ip address (what makes sense)
Advantage: performance, reliability and easier coding