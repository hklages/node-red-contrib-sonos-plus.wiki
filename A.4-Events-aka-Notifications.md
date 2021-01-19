Download at: [node-red-contrib-sonos-events](https://github.com/hklages/node-red-contrib-sonos-events)

> A single [Node-RED](https://nodered.org/) node to receive events from any [SONOS](https://www.sonos.com/) player in your local network.<br><br>
> Subscribe to a growing list of event types to get notifications about changes related to tracks, playback state, volume, mute state, group volume, group mute state, topology and more.<br><br>
> Reduce traffic and load by subscribing only to specific players and groups.

# Documentation

## Concept

There are three categories of events

> household - covering events related to changes in group, alarms, My Sonos, Music library updates and more.

You can subscribe to any player to receive the household events. Best is only one node and to use a link node.

> group - covering events related to changes in content being played, playback state, group volume/mutestate, and more.

To receive group events you MUST subscribe to the coordinator. Any other player in that group might publish none or wrong data!

> player - covering events related to changes in player volume/mutestate, device properties, audio line in and more
To receive events of a specific player, you must subscribe to this player :-).

At the bottom you find a page showing the different categories.

For each event, there is a one or more trigger (after that, new data will show up) and the data structure (what information is available) being provided.

## Quickstart

- Select the "Sonos events" node.
- in the property dialog
  - config node field: use the edit button to get in config node edit dialog but leave everything and do update
  - player name: use the search button an select a player
  - events: add ZoneGroupTopology allGroups
- close the node
- Connect all outputs with a debug node and deploy

`[{"id":"76f9f90.911aa08","type":"sonosevents-selection","z":"af7c69f0.7efe08","confignode":"43bd12ff.8ccaec","playerHostname":"192.168.178.35","events":[{"fullName":"ZoneGroupTopologyService.allGroups"}],"outputs":1,"x":950,"y":280,"wires":[["b49dfae8.105e08"]]},{"id":"b49dfae8.105e08","type":"debug","z":"af7c69f0.7efe08","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":1220,"y":280,"wires":[]},{"id":"43bd12ff.8ccaec","type":"sonosevents-config","name":"household","listenerHostname":"","listenerPort":""}]`

### Example Track changes

### Example Group Volume

### Example Playbackstate

## Events Details

### AudioIn playing

Usage: Audio in line is active and playing

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
playing              | boolean   |

### AVTransport basics

Usage: Changes in transportation satte (stream, queues, line in, joining a group, tv on/off)

Target: Coordinator!

Trigger: AVTransportURI, CurrentValidPlayModes, CurrentTransportActions, CurrentValidPlayModes, CurrentPlayMode

property                | type      | Additional information
----------------------- |:----------|:----------------------
uri                     | string    |
actions                 | string[]  | such as Stop, Next, and more
validPlayModes          | string[]  | such as SHUFFLE, NORMAL, ...
playMode                | string    | such as SHUFFLE, NORMAL
processingUnit          | string    | such as queue, stream, joiner, lineIn, tv, app

### AVTransport content

Usage: Changes in tracks being played: title, artist, art and more.

Target: Coordinator!

Trigger: EnqueuedTransportURIMetaData.UpnpClass, EnqueuedTransportURIMetaData.Title, CurrentTrackMetaData.Title, CurrentTrackMetaData.Artist, CurrentTrackMetaData.Album, CurrentTrackMetaData.AlbumArtUri but not the playbackstate!

property             | type      | Additional information
-------------------- |:----------|:----------------------
album                | string    |
artist               | string    |
title                | string    |
playbackstate        | string    | playing, stopped, ..

### AVTransport playbackstate

Usage: Changes in playbackstate. Keep in mind that transitioning takes place.

Target: Coordinator!

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
playbackstate        | string    | playing, stopped, transitioning

### DeviceProperties micEnabled

Usage: Some devices (Amazon/Google enabled) have a microphone.

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
micEnabled           | boolean   | microphone enabled

### GroupRenderingData groupMuteState

Usage: Changes in group mute state

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
groupMutestate       | string    | on|off

### GroupRenderingData groupVolume

Usage: Changes in group volume

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
groupVolume          | string    | range from 0 to 100

### RenderingControl mutestate

Usage: Changes in mutestate

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
mutestate              | string    | in range 0 to 100

### RenderingControl volume

Usage: Changes in volume

Trigger: Any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
volume              | string    | in range 0 to 100

### ZoneGroupState allgroups

Usage: Changes in group topology in any group: different members, get standalone, new coordinator and more

Target: Any player - Do not subscribe to multiple player, instead use a link node

Trigger: Any of the properties listed

property             | type                            | Additional information
-------------------- |:------------------------------- |:----------------------
allGroups           | Array of Group Object            |
. name
. coordinator
. members

![event categories](https://user-images.githubusercontent.com/17273119/103462283-6d216a80-4d24-11eb-8bcf-3abbd0aa7511.png
