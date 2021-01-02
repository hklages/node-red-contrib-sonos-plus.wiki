I just started work on a new package [node-red-contrib-sonos-events](https://github.com/hklages/node-red-contrib-sonos-events): 

> A set of [Node-RED](https://nodered.org/) nodes to receive events from [SONOS](https://www.sonos.com/) player in your local network.

> Subscribe to a growing list of event types to get notifications about changes related to tracks, playback state, volume, mute state, group volume, group mute state, topology, ...
> Reduce traffic and load by subscribing only to specific players and groups.

Release 0.0.10 is available at npm. 

# Documentation

## Concept

There are three categories of events and for each there is a node type:

- household for all events related to the topology (aka group), alarm clock and content directory
 - examples: changes in a group such as new coordinator, members leaving or joining a group, a new alarm, My Sonos items are added or deleted
- group for all events related to group (also stand alone player) operation and group rendering
 - examples: content being played in a group (title, artist, album, album art), playback state, group volume, group mute, ...
- player for all events related to device properties, rendering, audio line in, ...
 - volume, mute state, treble, bass, loudnes, line in connected, tv connected, ...

![event categories](https://user-images.githubusercontent.com/17273119/103462283-6d216a80-4d24-11eb-8bcf-3abbd0aa7511.png)

## Quickstart

## Examples

