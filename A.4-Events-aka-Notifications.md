Download at: [node-red-contrib-sonos-events](https://github.com/hklages/node-red-contrib-sonos-events)

> A single [Node-RED](https://nodered.org/) node to receive events from [SONOS](https://www.sonos.com/) player in your local network.<br><br>
> Subscribe to a growing list of event types to get notifications about changes related to tracks, playback state, volume, mute state, group volume, group mute state, topology and more.<br><br>
> Reduce traffic and load by subscribing only to specific players and groups.

# Documentation

## Concept

There are three categories of events

> household - covering events related to changes in group, alarms, My Sonos, Music library updates and more.

You can subscribe to any player to receive the household events. Best is only one node and to use a link node.

> group - covering events related to changes in content being played, playback state, group volume/mutestate, and more.

To receive group events you MUST subscribe to the coordinator - players in that group might publish none or wrong data!

> player - covering events related to changes in player volume/mutestate, device properties, audio line in and more
To receive events of a specific player, you must subscribe to this player :-). 

At the bottom you find a page showing the different categories.

For each event, there is a one or more trigger (after that, new data will show up) and the data structure (what information is available) being provided.

## Quickstart

... under construction

## Examples

... under construction

## Events

### AudioIn playing

Usage: Audio in line is active and playing

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
playing              | boolean   |

### AVTransport basics

Usage: changes in playbackstate, queue play mode, transportation (stream, queues, line in, joining a group)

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

Usage: changes in tracks being played: title, artist, art and more.

Target: Coordinator!

Trigger: EnqueuedTransportURIMetaData.UpnpClass, EnqueuedTransportURIMetaData.Title, CurrentTrackMetaData.Title, CurrentTrackMetaData.Artist, CurrentTrackMetaData.Album, CurrentTrackMetaData.AlbumArtUri

property             | type      | Additional information
-------------------- |:----------|:----------------------
album                | string    |
artist               | string    |
title                | string    |
playbackstate        | string    | playing, stopped, ..

### AVTransport playbackstate

Usage: changes in playbackstate. Keep in mind that transitioning takes place.

Target: Coordinator!

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
playbackstate        | string    | playing, stopped, transitioning

### DeviceProperties micEnabled

Usage: Some devices (Amazon/Google enabled) have a microphone.

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
micEnabled           | boolean   | microphone enabled

### GroupRenderingData groupMuteState

Usage: changes in group mute state

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
groupMutestate       | string    | on|off

### GroupRenderingData groupVolume

Usage: changes in group volume

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
groupVolume          | string    | range from 0 to 100

### RenderingControl mutestate

Usage: changes in mutestate

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
mutestate              | string    | in range 0 to 100

### RenderingControl volume

Usage: changes in volume

Trigger: any of the properties listed

property             | type      | Additional information
-------------------- |:----------|:----------------------
volume              | string    | in range 0 to 100

### ZoneGroupState allgroups

Usage: changes in group topology in any group: different members, get standalone, new coordinator and more

Target: any player - Do not subscribe to multiple player, instead use a link node

Trigger: any of the properties listed

property             | type                            | Additional information
-------------------- |:------------------------------- |:----------------------
allGroups           | Array of Group Object           | 
. name
. coordinator
. members

![event categories](https://user-images.githubusercontent.com/17273119/103462283-6d216a80-4d24-11eb-8bcf-3abbd0aa7511.png)