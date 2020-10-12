# Universal Node

Version 4.1.4 2020-10-12

There are 3 major command categories:

**Group:** Grouped player act almost in the same way as a stand alone player. The coordinator - there is exactly one per group - leads the group. The content ist played on all players in sync. Most of the commands such as playback (stop/play/ etc) are only allowed on the coordinator and ignored (throw error message) on joiner (aka all non -coordinator in a group).

Thats why in this package group commands are always and automatically beeing redirected to the _coordinator_.

The coordinators SONOS queue act as the group SONOS queue. Group mute will mute all player in the group. Group volume is very special. [See Group Volume](#Group-Volume)

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: In node-red-contrib-sonos-plus **standalone player** are treated as a group (with size 1)! So you should use the group commands to control standalone player!

**Player:** Commands are related to specific player, for instance volume, loudness, led, mute state and more. Sometimes it is required to be coordinator or a non-coodinator (= joiner) - therefore also these prefix exist.

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: For all group and player commands there are 2 options to specify the group/player:

1. Using the config node via ip-address/port or serial number (default)

2. Using msg.playerName with _SONOS player name_  such as 'Küche'. This overrules 1.

**Household:** Commands handle grouping/binding and the SONOS playlists (available on all player)

## List of Commands

Payload can be given in node dialog field state or as msg.payload.

### Coordinator

#### **coordinator.delegate**

Delegates coordinator role to another player in that group. Both player have to be in the same group and must be diferent from each other. The delegating player must be a coordinator.

|||||
:--- |:-------------- |:---------------- |:--
in   |payload         |string            |_Sonos player name_ of new _coordinator_
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

### Group

#### **group.adjust.volume**

Adjusts the group value based on the current group value. [See Group Volume](#Group-Volume)

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |volume adjustment (delta), range -100 to 100
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **group.cancel.sleeptimer**

Cancels the current sleeptimer - if one exists.

|||||
:--- |:-------------- |:-----------------|:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player  

#### **group.clear.queue**

Removes all entries from the SONOS queue. If the SONOS queue was activated it stops playing.

|||||
:--- |:-------------- |:-----------------|:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player  

#### **group.create.snap**

Creates a snapshot of the given group. It includes the group playback state and for each group member additional data. That output can be directly used in group.restore.snapshot.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
in   |snapVolumes     |boolean-optional  |player volumes are captured
in   |snapMutestates  |boolean-optional  |player mute states are captures
out  |payload         |object            |the saved data (snap)
out  |.playbackstate  |string            |group playback state
out  |.wasPlaying     |boolean           |true\|false
out  |.CurrentURI     |string            |URI, content
out  |.CurrentURIMetadata|string         |URI, meta data
out  |.NrTracks       |string            |number of tracks
out  |.Track          |number            |position in SONOS queue
out  |.TrackDuration  |string            |duration of current track in format hh:mm:ss
out  |.RelTime        |string            |position in track in format hh:mm:ss
out  |.members        |array of object   |each member data, first member is coordinator in group
out  |..[].urlHostname|string            |such as 192.168.178.37
out  |..[].port       |string            |such as 1400 (default)
out  |..[].sonosName  |string            |such as 'Küche'
out  |..[].volume     |string            |in range 0 to 100 - only if requested
out  |..[].mutestate  |string            |on\|off - only if requested

#### **group.create.volumesnap**

Creates a new group volume snapshot. That is being used in group.adjust/set.volume. [See Group Volume](#Group-Volume)

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **group.get.actions**

Outputs available actions of the currently played content.

|||||
:--- |:-------------- |:---------------  |:---  
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |string, csv list  |such as Set, Play, .. [See Values](#Values)

#### **group.get.crossfade group.get.mutestate

Outputs crossfade / mute state.  

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |string            |on\|off

#### **group.get.playbackstate**

Outputs playback state.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |string            |such as playing, Stopped, ... Valid values see chapter values.

#### **group.get.queue**

Outputs an array of queue items. Each item is an object.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |array of objects  |SONOS queue items
out  |.[].id          | string           |id  
out  |.[].parentID    | string           |parent id
out  |.[].title       | string           |title
out  |.[].artist      | string           |artist name
out  |.[].album       | string           |album name
out  |.[].albumArtURI | string           |URI, album Art
out  |.[].uri         | string           |URI, content

#### **group.get.sleeptimer**

Outputs sleeptimer.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |string            | the time in format h:mm:ss or if not set 'no time set'

#### **group.get.state**

Outputs several group states and properties.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |.playbackstate  |string            |valid values see chapter [See Values](#Values)  
out  |.coordinatorName|string            |_SONOS player name_ of _coordinator_
out  |.volume         |string            |group volume
out  |.muteState      |string            |group mute state - on\|off  
out  |.tvActivated    |boolean           |true if TV is activated  
out  |.queueActivated |boolean           |true if SONOS queue is activated  
out  |.queueMode      |string            |SONOS queue modes - [See values](#Values)
out  |.id             |string            |group id
out  |.name           |string            |group name
out  |.size           |number            |amount of members in group
out  |.members        |array of object   |all members in SONOS queue, coordinator is first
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
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |object            |
out  |.trackData      |object            |data related to the track: title, album, ...  
out  |.mediaData      |object            |data related to media: CurrentURI, CurrentURIMetaData, ...
out  |.positionData   |object            |additional data: TrackURI, TrackDuration, RelTime, ...  
out  |.albumArtURL    |string            |URI, albumArt  
out  |.title          |string            |current title
out  |.artist         |string            |current artist
out  |.radioId        |string            |TuneIn radio id if TuneIn is playing)
out  |.queueActivated |boolean           |true if SONOS queue is activated

#### **group.get.volume**

Output the group volume. [See Group Volume](#Group-Volume)

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
out  |payload         |string                |volume in range 0 to 100

#### **group.play**

Start playing content. Content must exist/have been set before.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players
in   |clearQueue      |boolean-optional      |if exist and true: clear the SONOS queue

#### **group.play.export**

Plays the given content. Payload should be exported by node My Sonos.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |content, see node My Sonos, mysonos.export.item
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.pause group.stop group.next.track group.previous track**

Executes just this action.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.play.notification**

Plays the given content (means notification) and then returns to the previous content (stations, track in SONOS queue). If volume is given all players uses the new volume for the notification!!!

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |URI, content being played as notification  
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and false: set new volume only on coordinator
in   |duration        |string-optional       |if exist: overrules the internal calculation for the notification. Format hh:mm:ss
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.play.queue**

Resumes playing tracks from the SONOS queue. SONOS queue must not be empty. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.play.snap

Plays the given content which should have been created with command group.create.snap. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |content, the saved data - see group.create.snap
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### **group.play.streamhttp**

Plays the given content. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |content, must be a valid http stream address for a station/stream/radio such as <http://www.fritz.de/live.m3u>
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### **group.play.track**

Starts playing from SONOS queue with the given track. SONOS queue must not be empty. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |position in SONOS queue - 1 to SONOS queue length
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### **group.play.tunein**

Starts playing the given TuneIn radio station. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |the TuneIn radio station id such as 's97033'
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### **group.queue.uri**

Adds the given URI to the end of the SONOS queue.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |URI, content to play
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.queue.urispotify**

Adds the given valid Spotify URI to the end of the SONOS queue.  URI can by playlist, album, track, ...
It is recommendat to use My Sonos instead.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |spotifiy UIR such as spotify:album:1TSZDcvlPtAnekTaItI3qO
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.remove.tracks**

Removes the given tracks from the SONOS queue.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |number/string         |start position of tracks to be removed - 1 to end of SONOS queue
in   |numberOfTracks  |number/string-optional|number of tracks, default is 1
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.save.queue**

Saves the content of the SONOS queue to a SONOS playlist.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |new SONOS playlist name
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.seek**

Moves to given absolut position in current song. This is only supported by some content - see group.get.actions.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |new position in format hh:mm:ss
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.seek.delta**

Moves forward/backward to given relative (ot current postion) position in current song. This is only supported by some content - see group.get.actions.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |new position in format +hh:mm:ss or -hh:mm:ss (back)
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.set.crossfade group.set.mutestate/**

Sets current group parameter for these items.  

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |on\|off
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

#### **group.set.queuemode**

Sets current SONOS queue mode.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            | queue mode such as SHUFFLE. [See Values](#Values)
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **group.set.sleeptimer**

Sets the new sleeptimer.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string            |new sleep timer in format h:mm:ss
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **group.toggle.playback**

Toggles the current playback state - stop turns to play and play turns to stop.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **group.set.volume/**

Sets group volume. [See Group Volume](#Group-Volume)

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |new group volume in range of 0 .. 100 to given player
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

### Household commands

#### **household.create.group**

Creates a new group based on payload.

|||||  
:--- |:-------------- |:---------------- |:---
in   |payload         |string, csv       |comma separated list of _SONOS player names_. First player will become _coordinator_ in that group.

#### **household.create.stereopair**

Creates a new stereopair of players - one for left one for right channel. Afterwards both act as one player.
Right player gets hidden/invisible. This command only works for specific type of SONOS players. Config node defines the right player.  

|||||  
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |left player name
in   |playerNameRight |string-optional   |defines the right player name and overrules the given config node.

#### **household.get.groups**

Outputs an array of all groups in household. Each group is an array of player objects. The coordinator is the first element (index 0). Invisible members are not shown.

|||||  
:--- |:-------------- |:---------------- |:---
out  |payload         |array of array of objects |all groups with all members (object)
out  |.[].urlHostname |string            |such as '192.168.178.37'
out  |.[].port        |string            |such as '1400' (default)
out  |.[].baseUrl     |string            |base urls such as <http://192.168.178.37:1400>
out  |.[].sonosName   |string            |such as 'Küche'
out  |.[].uuid        |string            |UUID such as 'RINCON_5CAAFD00223601400'
out  |.[].invisible   |boolean           |player is hidden, invisible

#### **household.get.sonosplaylists**

Outputs an array of all available SONOS playlists. Each item is an object.

|||||  
:--- |:-------------- |:---------------- |:---
out  |payload         |Object            |all groups with all members (object)
out  |.[].albumArt    |string            |URI, albumArt  
out  |.[].title       |string            |SONOS playlist title
out  |.[].uri         |string            |URI
out  |.[].upnpClass   |string            |upnp class
out  |.[].Id          |string            |object id
out  |.[].processingType|string          |queue or stream

#### **household.remove.sonosplaylist**

Removes the given SONOS playlist.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |SONOS playlist name
in   |ignoreNotExists |boolean           |if not exist: true

#### **household.separate.group**

All players in given group (defined by config node or msg.playerName) become standalone players.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **household.seperate.stereopair**

Separates a stereopair of players.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |SONOS player name of the left player

#### **household.test.player**

Tests whether a player is available. The player in config node should be different to the checked player!

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |_SONOS player name_ to be checked.

### Joiner Commands

#### **joiner.play.notification**

The player leaves the group, plays the given notification (only on that joiner - not on any other members of the group) and then rejoins the group again. The command only works on joiner not on coordinator.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |URI, content being played as notification  
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |duration        |string-optional       |if exist: overrules the internal calculation for the notification. Format hh:mm:ss
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player

### Player Commands

#### **player.adjust.volume**

Adjusts volume - base is current volume.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |corresponding value + (increase), - (decrease)
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **player.become.standalone**

Become standalone player and leaves any group.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **player.get.bass player.get.subgain player.get.treble**

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |number            |corresponding value, range -10 to 10

#### **player.get.dialoglevel player.get.led player.get.loudness player.get.mutestate player.get.nightmode**

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional |_SONOS player name_, overrules config node player  
out  |payload|string  |on\|off  

#### **player.get.properties**

Outputs the device properties.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |object            | see below
out  |.playerName     | string           | _SONOS player name_ such 'kitchen'
out  |.uuid           | string           | player UUID such as 'RINCON_949F3EC13B9901400'
out  |.serialNum      | string           | serial numbers such as '94-9F-3E-C1-3B-99:8'
out  |.MACAddress     | string           | mac address such as '94:9F:3E:C1:3B:99'
out  |.friendlyName   | string           | friendly name such as '192.168.178.36 - Sonos Beam'
out  |.modelName      | string           | model name such as 'Sonos Beam

and more!

#### **player.get.queue**

Outputs array of SONOS queue items. Each item is an object -see group.get.queue

#### **player.get.role**

Outputs the current role.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player
out  |payload         |string            | standalone \| joiner \| coordinator  
out  |playerName      |string            |_SONOS player name_

#### **player.get.volume**

Outputs the corresponding value.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS player name_, overrules config node player
out  |payload         |number                |volume in range 0 to 100

#### **player.join.group player.leave.group**

Player joins or leaves a group.

Recommendation: Use household.create.group, player.become.standalone

#### **player.play.avtransport**

Special command to set the AVTransport state. It can be used to switch to line in, TV, ... and even join a group.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |new avTransport such as: x-rincon-stream:RINCON_5CAAFD00223601400 (last digits: mac + 0 + port)
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **player.set.bass player.set.subgain player.set.treble**

Sets device properties to the given values.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |value in range -10 to 10
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### **player.set.dialoglevel player.set.led player.set.loudness player.set.mutestate player.set.nightmode**

Set the device property to given payload.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |on\|off
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

#### player.set.volume**

Sets the device to the paylaod value.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |value in range 0 to 100
in   |playerName      |string-optional   |_SONOS player name_, overrules config node player

## Definitions

Text&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;          |Meaning
:---------------------------- |:-------------------------------------------------------------------
_player_             |Any SONOS player. It has a unique ip address, serialnumber and _SONOS player name_
SONOS queue          |The one and only SONOS queue. Every SONOS player has one queue
SONOS playlist       |A playlist, created inside the SONOS system. Is available on all player in household
_SONOS player name_  |The SONOS player name being shown in the app, e. g. Kitchen
_group_              |A group is used to play content in sync on all player. I consider a stand alone player as group with one member. A group act almost like a single player.
_coordinator_        |In every group (also when stand alone) there is exactly one coordinator
_joiner_             |All non-coordinator in a group. There are none in a group with 1 player (stand alone player)
_stereopair          | Two players bind together - each for left/right channel. They act as one player (the other one is hidden)
URI                  | A Uniform Resource Identifier (URI) is a string of characters that unambiguously identifies a particular resource. To guarantee uniformity, all URIs follow a predefined set of syntax rules, but also maintain extensibility through a separately defined hierarchical naming scheme (e.g. http://). <https://en.wikipedia.org/wiki/Uniform_Resource_Identifier>
UUID                 | A universally unique identifier (UUID) is a 128-bit number used to identify information in computer systems such as 'RINCON_949F3EC13B9901400'
UDN                  | Unique Device Name such as 'uuid:RINCON_949F3EC13B9901400' (uuid:\<UUID\>)

## Values

Type|Valid values
:------------------|:-----------------------------------------------------------------------------------------
Player with TV     |'Sonos Beam'  'Sonos Playbar'  'Sonos Playbase'  'Sonos Arc'
Playback states    |'stopped'  'playing'  'paused'  'transitioning'  'no_media'
Queue modes        |'NORMAL'  'REPEAT_ONE'  'REPEAT_ALL'  'SHUFFLE'  'SHUFFLE_NOREPEAT'  'SHUFFLE_REPEAT_ONE'
Actions            | 'Set' 'Stop' 'Pause' 'Play' 'X_DLNA_SeekTime' 'Next' 'X_DLNA_SeekTrackNr'

## Group Volume

Although it is the average of all player volumes any change to it will taken in account the relation of player volumes to each others captured as a special point in time. You can create a new snapshot with group.create.snapvolume.

See also: [Groupvolume](https://community.webcore.co/t/sonos-group-volume-control/14341)
