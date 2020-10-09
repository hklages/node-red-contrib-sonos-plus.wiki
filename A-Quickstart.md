* Wire an inject node together with the universal node.
* Open the universal node and edit field config node
    - Push the search button, wait and select your player
    - Recommended: enter the corresponding ip address in the ip field
    - Give the config node a speaking name that you can find that player again
    - leave the config node dialog
* as command select 'group.play.tunein'
* as state enter 's24896"

Done. When you press inject Radio Arabella should play on your player (in case the player is not a joiner in a group)

![tunein](https://user-images.githubusercontent.com/17273119/95587613-8fb42800-0a42-11eb-85c9-936f14f7dc94.png)

Flow export: `[{"id":"72b9bcc7.b4a994","type":"inject","z":"fcb24b59.997048","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"","payloadType":"date","x":541,"y":1195,"wires":[["f033e838.6a1a98"]]},{"id":"f033e838.6a1a98","type":"sonos-universal","z":"fcb24b59.997048","confignode":"8d44022c.adb65","compatibilityMode":false,"command":"group.play.tunein","state":"s24896","stateType":"str","name":"","x":710,"y":1195,"wires":[["ac27fd2b.cb6cf"]]},{"id":"8d44022c.adb65","type":"sonos-config","z":"","name":"living","serialnum":"94-9F-3E-C1-3B-99:8","ipaddress":"192.168.178.36"}]`

