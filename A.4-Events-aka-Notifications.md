Download at: [node-red-contrib-sonos-events](https://github.com/hklages/node-red-contrib-sonos-events)

> A single [Node-RED](https://nodered.org/) node to receive events from [SONOS](https://www.sonos.com/) player in your local network.<br><br>
> Subscribe to a growing list of event types to get notifications about changes related to tracks, playback state, volume, mute state, group volume, group mute state, topology and more.<br><br>
> Reduce traffic and load by subscribing only to specific players and groups.

# Documentation

## Concept

There are three categories of events

- household - covering events related to changes in group, alarms, My Sonos, Music library updates and more. 
- group - covering events related to changes in group volume/mutestate, content being played, playback state and more
- player - covering events related to changes in player volume/mutestate, device properties, rendering, audio line in, ...

You can subscribe to any player to receive the household events. Best is only one node an use link nodes to send to other flows.
To receive group events you MUST subscribe to the player - players in that group might publish none or wrong data! To receive
events of a specific player, you must subscribe to this player :-). At the bottom you find a page showing the different categories.

For each event, there is a one or more trigger (after that, new data will show up) and the data structure (what information is available) being provided.

## Quickstart

... under construction

## Examples

... under construction

## Events

### AVTransport content

Usage: changes in tracks being played: title, artist, art and more.

Trigger: EnqueuedTransportURIMetaData.UpnpClass, EnqueuedTransportURIMetaData.Title, CurrentTrackMetaData.Title, CurrentTrackMetaData.Artist, CurrentTrackMetaData.Album, CurrentTrackMetaData.AlbumArtUri

property             | type      | Additional information
-------------------- |:----------|:----------------------
album                | string    |
artist               | string    |
title                | string    |
playbackstate        | string    | playing, stopped, ..

under construction

### AVTransport basics

Usage: changes in playbackstate, transportation (stream, queues, line in, joining a group)

Trigger: 

property             | type      | Additional information
-------------------- |:----------|:----------------------

### RenderingControl volume

Usage: changes in volume

Trigger: Volume

property             | type      | Additional information
-------------------- |:----------|:----------------------
 volume              | string    | in range 0 to 100

![event categories](https://user-images.githubusercontent.com/17273119/103462283-6d216a80-4d24-11eb-8bcf-3abbd0aa7511.png)