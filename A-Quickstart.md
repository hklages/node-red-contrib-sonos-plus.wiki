# Quickstart

## Play a TuneIn Radio Station

![flow](https://user-images.githubusercontent.com/17273119/95671472-f1d27180-0b97-11eb-9dcd-0a9bf18e6cb2.png)

* Wire an inject node together with universal node.
* Open the universal node and edit field config node
  * Push the search button, wait and select your player
  * Recommended: enter the corresponding ip address in the ip field
  * Give a speaking name to the config node
  * leave the config node dialog
* as command select 'group.play.tunein'
* as state enter 's24896'

![confignode](https://user-images.githubusercontent.com/17273119/95671459-bfc10f80-0b97-11eb-8a36-bd637abf1420.png)

![universalnode](https://user-images.githubusercontent.com/17273119/95671467-d6fffd00-0b97-11eb-8651-e252a67f83d0.png)

Done! When you press inject Radio Arabella should play on your player (in case the player is not a joiner in a group)

Flow export: `[{"id":"40cef2c3.a9cf9c","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":170,"y":120,"wires":[["86f159a4.aff2c8"]]},{"id":"86f159a4.aff2c8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.tunein","state":"s24896","stateType":"str","name":"","x":360,"y":120,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Start Playing Songs from the SONOS Queue (must not be empty!)

![queue](https://user-images.githubusercontent.com/17273119/95671576-14b15580-0b99-11eb-83bf-bccc7fdcd4ca.png)

* Wire an inject node together with universal node.
* Open the universal node and
  * reuse the config node kitchen from above
  * as command select 'group.play.queue'

Flow export: `[{"id":"6c4f999a.3ef0c8","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":168,"y":200,"wires":[["f13a087a.8d5e08"]]},{"id":"f13a087a.8d5e08","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.queue","state":"s24896","stateType":"str","name":"","x":351,"y":200,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Play any item from My Sonos

![export](https://user-images.githubusercontent.com/17273119/95671797-2ac01580-0b9b-11eb-88ed-26c4f3908670.png)

Use the official SONOS app and add stations, albums, playlists, songs, ... to the My Sonos tab (the one with the star). You can then use this node to select and play the  item - selection is by part of the title. Assuming that you added the station "KEXP" to My Sonos.

* Wire an inject node together with my sonos and with universal node.
* Open the universal node and reuse the config node kitchen from above
  * As command select group.play.export
* Open the mysonos node and
  * reuse the config node kitchen from above
  * As command select mysonos.export.item
  * As state use 'KEXP

![mysonos](https://user-images.githubusercontent.com/17273119/95671836-7ecafa00-0b9b-11eb-89da-b81ad8bc3742.png)

Flow export: `[{"id":"7a55ff53.293b2","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":159,"y":277,"wires":[["88d28897.ac7238"]]},{"id":"b91db42a.91a3f8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"group.play.export","state":"s24896","stateType":"str","name":"","x":549,"y":277,"wires":[[]]},{"id":"88d28897.ac7238","type":"sonos-manage-mysonos","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"mysonos.export.item","state":"KEXP","stateType":"str","name":"","x":339,"y":277,"wires":[["b91db42a.91a3f8"]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`

## Group 2 Player

![grouping](https://user-images.githubusercontent.com/17273119/95672018-7bd10900-0b9d-11eb-8d98-d25d0c7d78cf.png)

Assuming you own 2 SONOS player and did create 2 config nodes named 'kitchen', 'living' and the SONOS player names (see SONOS app) are 'Küchen', 'Wohnen'.

* Wire an inject node together with universal node.
* Open the universal node and
  * reuse the config node kitchen from above
  * as command select household.create.group
  * as state use 'Küche,Wohnen'

![group](https://user-images.githubusercontent.com/17273119/95672020-812e5380-0b9d-11eb-902c-cf7752d262cc.png)

Flow export: `[{"id":"f264caf7.761918","type":"inject","z":"b2388fad.b774e","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":160,"y":378,"wires":[["9268c532.234ce8"]]},{"id":"9268c532.234ce8","type":"sonos-universal","z":"b2388fad.b774e","confignode":"a0512c56.201a","compatibilityMode":false,"command":"household.create.group","state":"Küche,Wohnen","stateType":"str","name":"","x":370,"y":378,"wires":[[]]},{"id":"a0512c56.201a","type":"sonos-config","z":"","name":"Kitchen","serialnum":"5C-AA-FD-00-22-36:1","ipaddress":"192.168.178.37"}]`
