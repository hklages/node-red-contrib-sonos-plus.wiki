# Universal Node

There are 3 major command categories:

* Group: Commands are always redirected to the _coordinator_. This means that all other player in this group are impacted as they 'follow' the _coordinator_.

* Player: Commands are related to specific player, for instance volume, loudness, led, mute state and more. Sometimes it is required to be coordinator or a non-coodinator (= joiner) - therefore also these prefix exist.

* Household: Commands handle grouping/binding and the SONOS playlists (available on all player)

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: In node-red-contrib-sonos-plus **standalone player** are treated as a group (with size 1)! So you should use the group commands to control standalone player!

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: For all group and player commands there are 2 options to specify the group/player:

1. Using the config node via ip-address/port or serial number (default)

2. Using msg.playerName with _SONOS player name_  such as 'Küche'. This overrules 1.

## List of Commands

Payload can be specified in node dialog field state or as msg.payload.

### Coordinator

#### **coordinator.delegate**

Delegates coordinator role to another player in that group. Both player have to be in the same group and must be diferent from each other. The delegating player must be a coordinator.

|||||
:--- |:-------------- |:---------------- |:--
in   |payload         |string            |_Sonos player name_ of new _coordinator_
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

### Group

#### **group.adjust.volume**

Adjusts (plus/minus) the average group volume relative to current group volume. What is group volume: [Groupvolume](https://community.webcore.co/t/sonos-group-volume-control/14341)

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |volume adjustment, range -100 to 100m based on last volume snapshot
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.clear.queue**

Removes all entries from the SONOS queue. If the SONOS queue was activated it stops playing.

|||||
:--- |:-------------- |:-----------------|:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player  

#### **group.create.snap**

Creates a snapshot of the current group. It includes the group playback state and for each group member additional data. That output can be directly used in group.restore.snapshot.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
in   |snapVolumes     |boolean - optional|player volumes are captured
in   |snapMutestates  |boolean - optional|player mute states are captures
out  |payload         |object            |the saved data (snap)
out  |.playbackstate  |string            |group playback state
out  |.wasPlaying     |boolean           |true\|false
out  |.CurrentURI     |string            |URI - content
out  |.CurrentURIMetadata|string         |URI meta data
out  |.NrTracks       |string            |number of tracks
out  |.Track          |number            |position in queue
out  |.TrackDuration  |string            |duration of current track in format hh:mm:ss
out  |.RelTime        |string            |position in track in format hh:mm:ss
out  |.members        |array of object   |each member data, first member is coordinator in group
out  |..[].urlHostname|string            |such as 192.168.178.37
out  |..[].port       |string            |such as 1400 (default)
out  |..[].sonosName  |string            |such as 'Küche'
out  |..[].volume     |string            |in range 0 to 100 - only if requested
out  |..[].mutestate  |string            |on\|off - only if requested

#### **group.create.volumesnap**

Creates a new group volume snapshot. That is being used in group.adjust/set.volume. What is group volume: [Groupvolume](https://community.webcore.co/t/sonos-group-volume-control/14341)

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.get.actions**

Outputs available actions of the currently played content.  

|||||
:--- |:-------------- |:---------------  |:---  
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |string, csv list  |such as Set, Play, .. Valid list items see chapter values.

#### **group.get.crossfade group.get.mutestate

Outputs group states for crossfade / mute state.  

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |string            |on\|off

#### **group.get.playbackstate**

Outputs current group playback state.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |string            |such as playing, Stopped, ... Valid values see chapter values.

#### **group.get.queue**

Outputs an array of queue items. Each item is an object.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |array of objects  |queue items
out  |.[].id          | string           |id  
out  |.[].parentID    | string           |parent id
out  |.[].title       | string           |title
out  |.[].artist      | string           |artist name
out  |.[].album       | string           |album name
out  |.[].albumArtURI | string           |URI, album Art
out  |.[].uri         | string           |URI, content

#### **group.get.sleeptimer**

Outputs the sleeptimer.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |string            | the time in format h:mm:ss or if not set 'no time set'

#### **group.get.state**

Outputs current several group related data.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |.playbackstate  |string            |valid values see chapter Values  
out  |.coordinatorName|string            |_SONOS player name_ of _coordinator_
out  |.volume         |string            |group volume
out  |.muteState      |string            |group mute state - on\|off  
out  |.tvActivated    |boolean           |true if TV is activated  
out  |.queueActivated |boolean           |true if queue is activated  
out  |.queueMode      |string            |queue modes - see chapter values
out  |.id             |string            |group id
out  |.name           |string            |group name
out  |.size           |number            |amount of members in group
out  |.members        |array of object   |all members in queue, coordinator is first
out  |..[].urlHostname|string            |such as '192.168.178.37'
out  |..[].port       |string            |such as '1400' (default)
out  |..[].baseUrl    |string            |base urls such as <http://192.168.178.37:1400>
out  |..[].sonosName  |string            |such as 'Küche'
out  |..[].uuid       |string            |UUID such as 'RINCON_5CAAFD00223601400'
out  |..[].invisible  |boolean           |player is hidden, invisible

#### **group.get.trackplus**

Outputs data related to the currently played content.  

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |object            |
out  |.trackData      |object            |data related to the track: title, album, ...  
out  |.mediaData      |object            |data related to media: CurrentURI, CurrentURIMetaData, ...
out  |.positionData   |object            |additional data: TrackURI, TrackDuration, RelTime, ...  
out  |.albumArtURL    |string            |uri to albumArt  
out  |.title          |string            |current title
out  |.artist         |string            |current artist
out  |.radioId        |string            |TuneIn radio id (if TuneIn is playing)  
out  |.queueActivated |boolean           |is queue activated

#### **group.get.volume**

Output the group volume.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
out  |payload         |string            |volume in range 0 to 100

#### **group.play group.pause group.stop group.next.track group.previous track**

Executes the just this action on the coordinator - all player in group follow them.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.play.export**

Plays the content provided in payload on all players. Payload should be exported by node My Sonos.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |object            |object properties see node My Sonos, mysonos.export.item
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.play.notification**

Plays a notification - that means a specified content - and after having finished returns to the previous content.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |object  |content and metadata {uri: string , metaData: string , queue: boolean }  
in   |volume          |string/number - optional  |new volume for playing the notification
in   |sameVolume      |boolean - optional  |shall all players play the message at the specified volume (true is default)
in   |duration        |string - optional|duration in format hh:mm:ss, default is that program calculates the duration
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.play.queue**

Starts playing the tracks in the queue. Queue must not be empty. The volume will

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
in|volume |string/number - optional  |new volume
in|sameVolume|boolean - optional  |shall all players change to specified volume. Default is true

#### group.play.snap

Plays the data based on the created snapshot - see group.create.snap

|||||
:--- |:-------------- |:---------------- |:---
in  |payload |object|the saved data - see group.create.snap
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.play.streamhttp**

Plays the content provided in payload on all players.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string|must be a valid http stream address for a station/stream/radio such as <http://www.fritz.de/live.m3u>
in   |playerName      |string - optional |_SONOS player name_, overrules config node player

#### **group.play.track**

Starts playing from queue with the specified track. Play must not be empty.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  |position in queue
in   |playerName      |string - optional |_SONOS player name_, overrules config node player
in|volume |string/number - optional  |new volume
in|sameVolume|boolean - optional  |shall all players change to specified volume. Default is true

#### **group.queue.uri**

Adds the given uri to the end of the queue.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  |uri
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.queue.urispotify**

Adds the given valid Spotify uri to the end of the queue. Recommendation is to use My Sonos instead. Uri can by playlist, album, track, ...

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  | spotifiy uri such as spotify:album:1TSZDcvlPtAnekTaItI3qO
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.remove.tracks**

Removes the specified tracks from the queue.

|||||
:--- |:-------|:---------  |:---
in|payload |number/string  | start position of tracks to be removed
in|numberOfTracks| number/string - optional |number of tracks, default is 1
in|playerName |string - optional |_SONOS player name_ being shown in the app, e. g. Kitchen, overrules player given in config node

#### **group.save.queue**

Save the content of the queue to a SONOS playlists.

|||||
:--- |:-------  |:---------  |:---
in|payload|string|new playlist name
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.seek**

Moves forward in current song to specified absolut position - only if content allows this such as tracks in queue.

|||||
:--- |:-------  |:---------  |:---
in|payload|string|new position in format hh:mm:ss
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.seek.delta**

Moves forward in current song to specified position relative to current position - only if content allows this such as tracks in queue.

|||||
:--- |:-------  |:---------  |:---
in|payload|string|new position in format +hh:mm:ss or -hh:mm:ss (back)
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.set.crossfade group.set.mutestate group.set.volume/**

Sets current group parameter for these items.  

|||||
:--- |:-------  |:-----------------|:---
in|payload|string|all are on/off, volume 0 ... 100
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.set.queuemode**

Sets current group queue mode. There is no explicit get - you can see use group.get.state

|||||
:--- |:-------  |:-----------------|:---
in|payload|string| qeueu mode such as SHUFFLE - more see chapter Values
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **group.set.sleeptimer**

Sets the new sleeptimer for this group.  

|||||
:--- |:-------  |:----------------  |:---
in|playerName|string |new sleep timer in format h:mm:ss
in|playerName|string - optional  |_SONOS player name_ being shown in the app, e. g. Kitchen, overrules player given in config node

#### **group.toggle.playback**

Toggles the current playback state - stop to play and play to stop.

|||||
:--- |:-------  |:----------------  |:---
in|playerName|string - optional  |_SONOS player name_ being shown in the app, e. g. Kitchen, overrules player given in config node

### Household commands

#### **household.create.group**

Creates a new group based on payload.

|||||  
:--- |:-------------- |:---------------- |:---
in  |payload  |string |comma separated list of _SONOS player names_. First player will become _coordinator_ in that group.

#### **household.create.stereopair**

Creates a new stereopair of players - one for left one for right channel. Config node defines the right player.
left player gets hidden.

|||||  
:--- |:-------------- |:---------------- |:---
in  |payload|string  |left player name
in  |playerNameRight | string - optional | defines the right player name and overrules the given config node.

#### **household.get.groups**

Outputs an array of groups. Each groups is an array of players. The coordinator is the first element (index 0).
Invisible members are not shown.

|||||  
:--- |:-------------- |:---------------- |:---
out  |payload  |array of array of objects |all groups with all members (object)
out  |payload[].urlHostname |string |ip address such as 192.168.178.37
out  |payload[].urlPort  |string |port such as 1400
out  |payload[].baseUrl  |string |baseUrl such as <http://192.168.178.37:1400>
out  |payload[].uuid  |string |uuid such as RINCON_xxxxxx
out  |payload[].sonosName|string |_SONOS player name_ suchs as kitchen

#### **household.get.sonosplaylists**

Outputs an array of all available SONOS playlists. Each item is an object.

|||||  
:--- |:-------------- |:---------------- |:---
out  |payload  |Object |all groups with all members (object)
out  |payload[].albumArt  |string  |uri to albumArt  
out  |payload[].title  |string  |playlist title
out  |payload[].uri |string  |URI
out  |payload[].metadata  |string  |metadata (not used)
out  |payload[].upnpClass |string  |upnp claus (not used)
out  |payload[].artist |string  |playlist artist
out  |payload[].sid |string  |service id (not used)
out  |payload[].radioId|string  |Tune in Radio id (not used)
out  |payload[].processingType  |string  |queue or stream

#### **household.remove.sonosplaylist**

Removes the specified SONOS playlist.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  |SONOS playlist name, case sensitive. It can be looked up in then SONOS app.

#### **household.separate.group**

All players become standalone players

#### **household.seperate.stereopair**

Separates a stereopair of players. (????? Is it necessary to send to right or left? )

#### **household.test.player**

Tests whether a player is available. The player in config node should be different to the checked player!

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  |_SONOS playlist name_ to be checked.

### Joiner Commands

#### **joiner.play.notification**

Plays a notification on a joiner (only on that joiner - not on other members of the group) and then rejoins the group again.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|object  |content and metadata {uri: string , metaData: string , queue: boolean }  
in|volume |string/number - optional  |new volume for playing the notification
in|sameVolume|boolean - optional  |shall all players play the message at the specified volume (true is default)
in|duration  |string - optional|duration in format hh:mm:ss, default is that program calculates the duration
in|playerName|string - optional|_SONOS player name_ being shown in the app, e. g. Kitchen, overrules player given in config node

### Player Commands

#### **player.adjust.volume**

Adjusts the player volume - base is current volume.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|number/string  |corresponding value + (increase), - (decrease)
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **player.become.standalone**

Become standalone player and leaves any group.

|||||
:--- |:-------  |:---------  |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **player.get.bass player.get.volume player.get.subgain player.get.treble**

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere
out  |payload|number  |corresponding value  

#### **player.get.properties**

Outputs the player properties.

|||||
:--- |:-------------- |:---------------- |:---
in|playerName |string - optional |_SONOS player name_ being shown in the app, e. g. Kitchen, overrules player given in config node
out  |payload|object  | see below
out  |payload.playerName | string | _SONOS player name_ such 'kitchen'
out  |payload.uuid | string | player uuid such as 'RINCON_949F3EC13B9901400'
out  |payload.serialNum  | string | serial numbers such as '94-9F-3E-C1-3B-99:8'
out  |payload.MACAddress | string | mac address such as '94:9F:3E:C1:3B:99'
out  |payload.friendlyName | string | friendly name such as '192.168.178.36 - Sonos Beam'
out  |payload.modelName  | string | model name such as 'Sonos Beam
and more!

#### **player.get.queue**

Outputs array of queue items of the specified player. Each item is an object -see group.get.queue

#### **player.get.dialoglevel player.get.led player.get.loudness player.get.mutestate player.get.nightmode**

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere  
out  |payload|string  |on\|off  

#### **player.get.role**

Outputs the current role of the player.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere  
out  |payload|string  | standalone \| joiner \| coordinator  
out  |playerName|string  |_SONOS player name_

#### **player.join.group player.leave.group**

Player joins or leaves a group.

Recommendation: Use household.create.group, player.become.standalone

#### **player.set.dialoglevel player.set.led player.set.loudness player.set.mutestate player.set.nightmode**

Set the device status the given payload.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|string  |on\|off
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **player.play.avtransport**

Special command to set the AVTransport state. It can be used to switch to line in, TV, ... and even join a group.

|||||
:--- |:-------  |:---------  |:---
in|payload|string  |new avTransport state such as: x-rincon-stream:RINCON_5CAAFD00223601400 (last digits: mac + 0 + port)
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

#### **player.set.bass player.set.volume player.set.subgain player.set.treble**

Sets the device to the paylaod value.

|||||
:--- |:-------------- |:---------------- |:---
in|payload|number/string  |corresponding value
in   |playerName      |string - optional |_SONOS player name_, overrules config node playere

------------------------

## Definitions

Text  |Meaning
:--------------------|:-------------------------------------------------------------------
_player_ |Any SONOS player. It has a unique ip address, serialnumber and _SONOS player name_
_SONOS player name_  |The SONOS player name being shown in the app, e. g. Kitchen
_group_  |A group is used to play content in sync on all player. I consider a stand alone player as group with one member. A group act almost like a single player.
_coordinator_  |In every group (also when stand alone) there is exactly one coordinator
_joiner_ |All non-coordinator in a group. There are none in a group with 1 player (stand alone player)
_stereopair_| Two players bind together - each for left/right channel. They act as one player (the other one is hidden)
URI| A Uniform Resource Identifier (URI) is a string of characters that unambiguously identifies a particular resource. To guarantee uniformity, all URIs follow a predefined set of syntax rules, but also maintain extensibility through a separately defined hierarchical naming scheme (e.g. http://). <https://en.wikipedia.org/wiki/Uniform_Resource_Identifier>
UUID  | A universally unique identifier (UUID) is a 128-bit number used to identify information in computer systems such as 'RINCON_949F3EC13B9901400'
UDN| Unique Device Name such as 'uuid:RINCON_949F3EC13B9901400' (uuid:\<UUID\>)

## Values (selection)

Type|Valid values
:------------------|:-----------------------------------------------------------------------------------------
Player with TV |'Sonos Beam'  'Sonos Playbar'  'Sonos Playbase'  'Sonos Arc'
Playback states|'stopped'  'playing'  'paused'  'transitioning'  'no_media'
Queue modes |'NORMAL'  'REPEAT_ONE'  'REPEAT_ALL'  'SHUFFLE'  'SHUFFLE_NOREPEAT'  'SHUFFLE_REPEAT_ONE'
