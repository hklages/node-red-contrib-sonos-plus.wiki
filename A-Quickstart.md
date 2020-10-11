# Quickstart

## Play a TuneIn Radio Station ( simple test to verify installation)

<img src= https://user-images.githubusercontent.com/17273119/95672270-bb98f000-0b9f-11eb-9be3-a20cae859dba.png width="45%" height="45%"/>

* Wire an inject node together with universal node.
* Open the universal node and
  * edit field config node
    * Push the search button, wait and select your player
    * Recommended: enter the corresponding ip address in the ip field
    * Give a speaking name to the config node - here 'Kitchen'
    * Add the config node (Add button)
  * As command select 'group.play.tunein'
  * As state enter 's24896' - Done!

<img src= https://user-images.githubusercontent.com/17273119/95671459-bfc10f80-0b97-11eb-8a36-bd637abf1420.png width="45%" height="45%"/> <img src=https://user-images.githubusercontent.com/17273119/95671467-d6fffd00-0b97-11eb-8651-e252a67f83d0.png width="45%" height="45%"/>)

Flow export: `[{"id":"40cef2c3.a9cf9c","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":170,"y":120,"wires":[["86f159a4.aff2c8"]]},{"id":"86f159a4.aff2c8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.tunein","state":"s24896","stateType":"str","name":"","x":360,"y":120,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Start Playing Songs from the SONOS Queue (must not be empty!)

<img src= https://user-images.githubusercontent.com/17273119/95672268-bb005980-0b9f-11eb-8dfe-f05fd5c319f8.png width="45%" height="45%"/>

* Wire an inject node together with universal node.
* Open the universal node and
  * Reuse the config node 'Kitchen' from above
  * As command select 'group.play.queue'

Flow export: `[{"id":"6c4f999a.3ef0c8","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":168,"y":200,"wires":[["f13a087a.8d5e08"]]},{"id":"f13a087a.8d5e08","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.queue","state":"s24896","stateType":"str","name":"","x":351,"y":200,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Play any item from My Sonos

<img src= https://user-images.githubusercontent.com/17273119/95672269-bb98f000-0b9f-11eb-86b8-085d26aba723.png width="45%" height="45%"/>)

Use the official SONOS app and add stations, albums, playlists, songs, ... to the My Sonos tab (the one with the star). You can then use this node to select and play the  item - selection is by part of the title. Assuming that you added the station "KEXP" to My Sonos.

* Wire an inject node together with my sonos and with universal node.
* Open the universal node and reuse the config node 'Kitchen' from above
  * As command select group.play.export
* Open the mysonos node and
  * Reuse the config node 'Kitchen' from above
  * As command select mysonos.export.item
  * As state use 'KEXP' - the name of the My Sonos item, could be part of it

<img src= https://user-images.githubusercontent.com/17273119/95671836-7ecafa00-0b9b-11eb-89da-b81ad8bc3742.png width="45%" height="45%"/>)

Flow export: `[{"id":"7a55ff53.293b2","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":159,"y":277,"wires":[["88d28897.ac7238"]]},{"id":"b91db42a.91a3f8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.export","state":"s24896","stateType":"str","name":"","x":549,"y":277,"wires":[[]]},{"id":"88d28897.ac7238","type":"sonos-manage-mysonos","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"mysonos.export.item","state":"KEXP","stateType":"str","name":"","x":339,"y":277,"wires":[["b91db42a.91a3f8"]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Group 2 Player

<img src= https://user-images.githubusercontent.com/17273119/95672266-ba67c300-0b9f-11eb-989d-774ecb356810.png width="45%" height="45%"/>)

Assuming you own 2 SONOS player and did create 2 config nodes named 'Kitchen' and the SONOS player names (see SONOS app) are 'Küche', 'Wohnen'.

* Wire an inject node together with universal node.
* Open the universal node and
  * Reuse the config node 'Kitchen' from above
  * As command select household.create.group
  * As state use 'Küche,Wohnen'

<img src= https://user-images.githubusercontent.com/17273119/95673606-6b735b00-0baa-11eb-8a27-86b0721e338b.png width="45%" height="45%"/>)

Flow export: `[{"id":"f264caf7.761918","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":160,"y":378,"wires":[["9268c532.234ce8"]]},{"id":"9268c532.234ce8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"household.create.group","state":"Küche,Wohnzimmer","stateType":"str","name":"","x":370,"y":378,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`
