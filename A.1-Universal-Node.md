## Overview

Important: In `node-red-contrib-sonos-plus` **standalone player** are treated as a group (with size 1)! So you should use the group commands to control standalone player!

There are 3 major command categories:

### Group

The coordinator - there is exactly one per group - leads the group. The content ist played on all players in sync. Most of the commands such as playback (stop/play/ etc) are only allowed on the coordinator and ignored (throw error message) on joiner (aka all non -coordinator in a group).

!!!! Thats why in this package group commands are always and automatically being redirected to the _coordinator_.

The coordinators _SONOS-Queue_ act as the group _SONOS-Queue_. Group mute will mute all player in the group. Group volume is very special [see group volume](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Group-Volume).

### Player

Commands are related to specific player, for instance volume, loudness, led, mute state and more. Sometimes it is required to be coordinator or a non-coodinator (= joiner) - therefore also these prefix exist.

Important: For all group and player commands there are 2 options to specify the group/player:

1. Using the config node (default)

2. Using msg.playerName with _SONOS-Playername_  such as 'SonosKueche'. This overrules 1.

### Household

Commands handle grouping/binding and the _SONOS-Playlist_s (available on all player)

## List of Commands

The state (**payload**) can be given in node dialog field payload or as msg.payload.
The command (**topic**) can be given in node dialog field topic or as msg.topic.

msg.nrcspCmd is being created and holds the used commands (from msg.topic or dialog).

msg.payload gets modified, if you use the dialog or if the command outputs data.

### Coordinator

#### coordinator.delegate

Delegates coordinator role to another player in that group. Both player have to be in the same group and must be different from each other. The delegating player must be a coordinator.

|||||
:--- |:-------------- |:---------------- |:--
in   |payload         |string            |_SONOS-Playername_ of new _coordinator_
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

### Group

#### group.adjust.volume

Adjusts the group value based on the current group value [see group volume](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Group-Volume).

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |number/string     |volume adjustment (delta), range -100 to 100
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |newVolume       |string            | new volume after adjustment

#### group.cancel.sleeptimer

Cancels the current sleeptimer - if one exists.

|||||
:--- |:-------------- |:-----------------|:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player  

#### group.clear.queue

Removes all entries from the _SONOS-Queue_. If the _SONOS-Queue_ was activated it stops playing.

|||||
:--- |:-------------- |:-----------------|:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player  

#### group.create.snap

Creates a snapshot of the given group. It includes the group playback state and for each group member additional data. That output can be directly used in group.play.snap. The queue state such as "shuffle" and the queue content is not captured.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
in   |snapVolumes     |boolean-optional  |player volumes are captured
in   |snapMutestates  |boolean-optional  |player mute states are captures
out  |payload         |object            |the saved data (snap)
out  |.playbackstate  |string            |group playback state
out  |.wasPlaying     |boolean           |true\|false
out  |.CurrentURI     |string            |URI, content
out  |.CurrentURIMetadata|string         |URI, meta data
out  |.NrTracks       |string            |number of tracks
out  |.Track          |number            |position in _SONOS-Queue_
out  |.TrackDuration  |string            |duration of current track in format hh:mm:ss
out  |.RelTime        |string            |position in track in format hh:mm:ss
out  |.membersData    |array of object   |each member data, first member is coordinator in group
out  |..[].urlSchemeAuthority  |string            |such as "http://192.168.178.37:1400"
out  |..[].playerName |string            |such as 'Küche'
out  |..[].volume     |string            |in range 0 to 100 - only if requested othwerise -1
out  |..[].mutestate  |string            |on\|off - only if requested otherwise null

#### group.create.volumesnap

Creates a new group volume snapshot. That is being used in group.adjust/set.volume [see group volume](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Group-Volume).

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### group.get.actions

Outputs available actions of the currently played content.

|||||
:--- |:-------------- |:---------------  |:---  
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string, csv list  |such as Set, Play, .. [see values](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Values)

#### group.get.crossfade group.get.mutestate

Outputs crossfade / mute state.  

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string            |on\|off

#### group.get.members

Outputs an array with all members of current group. Coordinator is first in array.
Hidden player are not shown!  

|||||
:--- |:-------------- |:--------------- |:---
in   |playerName      |string-optional  |_SONOS-Playername_, overrules config node player
out  |.[].urlObject   |string           |such as 'http://192.168.178.37:1400'
out  |.[].playerName  |string           |such as 'Küche'
out  |.[].uuid        |string           |_UUID_ such as 'RINCON_5CAAFD00223601400'
out  |.[].invisible   |boolean          |player is hidden, invisible
out  |.[].channelMapSet|string          |channel Map - indicator for paired
out  |.[].groupId     |string           |group id

#### group.get.playbackstate

Outputs playback state.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string            |such as playing, stopped, ... Valid values see chapter values.

#### group.get.queue

Outputs an array of queue items. Each item is an object.

|||||
:--- |:---------------- |:--------------- |:---
in   |playerName        |string-optional  |_SONOS-Playername_, overrules config node player
out  |payload           |array of objects |_SONOS-Queue_ items
out  |.[].id            |string           |id  
out  |.[].title         |string           |title
out  |.[].artist        |string           |artist name
out  |.[].album         |string           |album name
out  |.[].uri           |string           |URI, content
out  |.[].metadata      |string           |DIDL-Lite
out  |.[].artUri        |string           |URI, album Art
out  |.[].sid           |string           |_Music Service_ id
out  |.[].serviceName   |string           |_Music Service_ name
out  |.[].upnpClass     |string           |UPnP Class
out  |.[].processingType|string           | queue

#### group.get.queue.length

Outputs the current length of the _SONOS-Queue_.

|||||
:--- |:---------------- |:--------------- |:---
in   |playerName        |string-optional  |_SONOS-Playername_, overrules config node player
out  |payload           |integer          |_SONOS-Queue_ items

#### group.get.sleeptimer

Outputs sleeptimer.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string            |the time in format h:mm:ss or if not set 'none'

#### group.get.state

Outputs several group states and properties.

|||||
:--- |:-------------- |:--------------- |:---
in   |playerName      |string-optional  |_SONOS-Playername_, overrules config node player
out  |payload         |object           |
out  |.playbackstate  |string           |valid values see chapter [see values](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Values)  
out  |.coordinatorName|string           |_SONOS-Playername_ of _coordinator_
out  |.volume         |string           |group volume
out  |.muteState      |string           |group mute state - on\|off  
out  |.tvActivated    |boolean          |true if TV is activated  
out  |.queueActivated |boolean          |true if _SONOS-Queue_ is activated  
out  |.queueMode      |string           |_SONOS-Queue_ modes - [see values](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Values)
out  |.id             |string           |group id
out  |.size           |number           |amount of members in group
out  |.members        |array of object  |all members in _SONOS-Queue_, coordinator is first
out  |.[].urlObject   |string           |such as 'http://192.168.178.37:1400'
out  |.[].playerName  |string           |such as 'Küche'
out  |.[].uuid        |string           |_UUID_ such as 'RINCON_5CAAFD00223601400'
out  |.[].invisible   |boolean          |player is hidden, invisible
out  |.[].channelMapSet|string          |channel Map - indicator for paired
out  |.[].groupId     |string           |group id

#### group.get.trackplus

Outputs data related to the currently played content.  

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |object            |
out  |.mediaData      |object            |data related to media: CurrentURI, CurrentURIMetaData, ...
out  |.positionData   |object            |additional data: TrackURI, TrackDuration, RelTime, ...  
out  |..trackData     |object            |data related to the track: title, album, ...  
out  |.title          |string            |current title
out  |.artist         |string            |current artist
out  |.album          |string            |current album
out  |.radioId        |string            |TuneIn radio id if TuneIn is playing
out  |.serviceId      |string            |_Music Service_ id
out  |.serviceName    |string            |_Music Service_ name such as Spotify
out  |.artUri         |string            |URI, albumArt  
out  |.stationArtUri  |string            |Station art (if available)
out  |.queueActivated |boolean           |true if _SONOS-Queue_ is activated

#### group.get.volume

Output the group volume [see group volume](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Group-Volume).

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
out  |payload         |string                |volume in range 0 to 100

#### group.play

Start playing content. Content must exist/have been set before.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.play.export

Please consider to use group.play.mysonos or group.play.library.* instead.

Plays the given content. Payload should be exported by node My Sonos.

Caution: If clearQueue = false and the exported item is of type queue it is added at the end of the queue. Queue item 1 starts to play.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |content, see node My Sonos, mysonos.export.item
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players
in   |clearQueue      |boolean-optional      |if true and export.queue = true the queue is cleared. Default is true

#### group.play.library.album \| group.play.library.artist \| group.play.library.playlist \| group.play.library.track

Plays the given _Music Library_ album \| artist \| playlist \| track (first one matching) on that group.

Caution: If clearQueue = false the item it is added at the end of the queue. Queue item 1 starts to play.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                | search string to identify the _Music Library_ (album\|playlist\|track) - field title
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players
in   |clearQueue      |boolean-optional      |if true and export.queue = true the queue is cleared. Default is true

#### group.play.mysonos

Plays the given My Sonos title (first one matching) on that group.

Caution: If clearQueue = false the item it is added at the end of the queue. Queue item 1 starts to play.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                | search string to identify the My Sonos item - field title
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players
in   |clearQueue      |boolean-optional      |if true and export.queue = true the queue is cleared. Default is true

#### group.pause group.stop group.next.track group.previous track

Executes just this action.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.play.notification

Plays the given content (means notification) and then returns to the previous content (stations, track in _SONOS-Queue_). If volume is given all players uses the new volume for the notification!!!

Depending on the required changes this command may take some seconds to complete. During this time there should not be any other commands as they might interfere (solution: queue commands)

Caution: For msg.duration and msg.volume (if string) a strict REGEX check is used and will throw an error.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |URI, content being played as notification  
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and false: set new volume only on coordinator
in   |duration        |string-optional       |REGEX check. if exist: overrules the internal calculation for the notification. Format hh:mm:ss. Don't add additional blanks or whitespace.
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.play.queue

Resumes playing tracks from the _SONOS-Queue_. _SONOS-Queue_ must not be empty. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.play.snap

Plays the given content which should have been created with command group.create.snap. If volume is given, the given player will use that volume. The queue state (normal, shuffle, ...) and the group topology should not have changed!

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |content, the saved data - see group.create.snap
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.play.streamhttp

Plays the given http/https stream. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |content, must be a valid http stream address for a station/stream/radio such as <http://www.fritz.de/live.m3u>
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.play.track

Starts playing from _SONOS-Queue_ with the given track. _SONOS-Queue_ must not be empty. If volume is given, the given player will use that volume.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |position in _SONOS-Queue_ - 1 to _SONOS-Queue_ length
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.play.tunein

Starts playing the given TuneIn radio station. If volume is given, the given player will use that volume.

Caution: For the payload a strict REGEX check is used and will throw an error. See the following table for details.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |REGEX check. the TuneIn radio station id such as 's97033'. Don't add additional blanks or whitespace.
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |sameVolume      |boolean-optional      |if exist and true: set volume on all players

#### group.queue.library.album \| group.queue.library.artist \| group.queue.library.playlist \| group.queue.library.track

Plays the given _Music Library_ album \| artist \| playlist \| track (first one matching) on that group. If queue is in SHUFFLE mode, the queued song will play next.

Caution: If clearQueue = false the item it is added at the end of the queue.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                | search string to identify the _Music Library_ (album\|playlist\|track) - field title
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
in   |clearQueue      |boolean-optional      |if true and export.queue = true the queue is cleared. Default is true
out  |newQueueLength  |integer               |New _SONOS-Queue_ length
out  |firstTrackNumberEnqueued |integer      |Position, where new song is inserted

#### group.queue.uri

Adds the given URI to the end of the _SONOS-Queue_. If queue is in SHUFFLE mode, the queued song will play next.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |URI, content to play
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
out  |newQueueLength  |integer               |New _SONOS-Queue_ length
out  |firstTrackNumberEnqueued |integer      |Position, where new song is inserted

#### group.queue.urispotify

Adds the given valid Spotify URI to the end of the _SONOS-Queue_.  URI can by playlist, album, track and more.
If queue is in SHUFFLE mode, the queued song will play next.

It is recommended to use My Sonos instead.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |Spotifiy URI such as
||||spotify:track:5AdoS3gS47x40nBNlNmPQ8
||||spotify:album:1TSZDcvlPtAnekTaItI3qO
||||     spotify:artistTopTracks:1dfeR4HaWDbWqFHLkxsg1d
||||spotify:user:spotify:playlist:37i9dQZEVXbMDoHDwVN2tF'
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
out  |newQueueLength  |integer               |New _SONOS-Queue_ length
out  |firstTrackNumberEnqueued |integer      |Position, where new song is inserted

#### group.remove.tracks

Removes the given tracks from the _SONOS-Queue_.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string/number         |start position of tracks to be removed - 1 to end of _SONOS-Queue_. If string then REGEX check!
in   |numberOfTracks  |string/number-optional|number of tracks, default is 1. If string then REGEX check!
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.save.queue

Saves the content of the _SONOS-Queue_ to a _SONOS-Playlist_.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |new _SONOS-Playlist_ name
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.seek

Moves to given absolute position in current song. This is only supported by some content - see group.get.actions.

Caution: For the payload a strict REGEX check is used and will throw an error. See the following table for details.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |REGEX check: new position in format hh:mm:ss. Don't add additional blanks or whitespace.
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.seek.delta

Moves forward/backward to given relative (ot current position) position in current song. This is only supported by some content - see group.get.actions.

Caution: For the payload a strict REGEX check is used and will throw an error. See the following table for details.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |REGEX check: new position in format +hh:mm:ss or -hh:mm:ss (back). Don't add additional blanks or whitespace.
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.set.crossfade

Sets current group parameter crossfade state - must be supported by current playing content.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |on\|off
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.set.mutestate

Sets current group mute state.  

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |on\|off
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### group.set.queuemode

Sets current _SONOS-Queue_ mode.

Caution: For the payload a strict REGEX check is used and will throw an error. See the following table for details.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |REGEX check: queue mode such as SHUFFLE. Mixed case is allowed. [see values](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Values).
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### group.set.sleeptimer

Sets the new sleeptimer.

Caution: For the payload a strict REGEX check is used and will throw an error. See the following table for details.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string            |REGEX check. new sleep timer in format hh:mm:ss. Don't add additional blanks or whitespace.
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### group.toggle.playback

Toggles the current playback state - stop turns to play and play turns to stop.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### group.set.volume/

Sets group volume [see group volume](https://github.com/hklages/node-red-contrib-sonos-plus/wiki#Group-Volume).

|||||
:--- |:-------------- |:----------------------- |:---
in   |payload         |string                   |new group volume in range of 0 .. 100 to given player
in   |playerName      |string/number-optional   |_SONOS-Playername_, overrules config node player. If string then REGEX check!

### Household commands

#### household.create.group

Creates a new group based on payload.

Caution: For the payload (csv list) a strict REGEX check is used and will throw an error. See the following table for details. The names are _SONOS-Playernames_ and NOT the config names!

Depending on the required changes this command may take some seconds to complete. During this time there should not be any other commands as they might interfere (solution: queue commands)

In case you prefer JSON over csv, please use the Node-RED build in "csv" node to convert from JSON to csv (with default option comma).

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string, csv       |REGEX check: comma separated list of _SONOS-Playernames_. First player will become _coordinator_ in that group. Don't add any additional blank or whitespace - just the _SONOS-Playernames_, separated by comma. _SONOS-Playernames_ must start with character or digit followed by blank ",:.-\_" character, digit. Only a few international characters are allowed ÄÖÜäöü. Let me know if you have a special _SONOS-Playername_.

#### household.create.stereopair

Creates a new stereopair of players - one for left, one for right channel. Afterwards both act as one player.
Right player gets hidden/invisible. This command only works for specific type of _SONOS-Players_.
> payload and playerNameRight are required! Config node player is always being overruled!

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |left _SONOS-Playername_
in   |playerNameRight |string            |right _SONOS-Playername_

#### household.disable\|enable.alarm

Enables/disables the given alarm.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            | alarm ID

#### household.get.alarms

Outputs an array of all alarms and the current alarm list identifier.

|||||
:--- |:-------------- |:---------------- |:---
out  |payload         |object
out  |currentAlarmListVersion|string  |current alarm list version
out  |array of alarm objects
out  |.[].ID         |string          |such as 21, 40, ...
out  |.[].StartTime  |string          |such as 07:00:00
out  |.[].Duration   |string          |such as 02:00:00
out  |.[].Recurrence |string          |such as DAILY
out  |.[].Enabled    |string          |0 for disabled \| 1 for enabled
out  |.[].RoomUUID   |string          |such as RINCON_B8E9375831C001400
out  |.[].ProgramURI |string          |x-rincon-buzzer:0
out  |.[].ProgramMetaData     |string |
out  |.[].PlayMode   |string          |such as SHUFFLE
out  |.[].Volume     |string          |0 ... 100
out  |.[].IncludeLinkedZones |string  |0 for single \| 1 for group

#### household.get.groups

Outputs an array of all groups in household. Each group is an array of player objects. The coordinator is the first element (index 0). Invisible members are not shown.

|||||
:--- |:-------------- |:---------------- |:---
out  |payload         |array of array of objects |all groups with all members (object)
out  |.[].urlObject   |string            |such as 'http://192.168.178.37:1400'
out  |.[].playerName  |string            |such as 'Küche'
out  |.[].uuid        |string            |_UUID_ such as 'RINCON_5CAAFD00223601400'
out  |.[].invisible   |boolean           |player is hidden, invisible
out  |.[].channelMapSet|string           |channel Map - indicator for paired
out  |.[].groupId     |string            |group id

#### household.get.sonosplaylists

Outputs an array of all available _SONOS-Playlist_s. Each item is an object.

|||||
:--- |:-------------- |:---------------- |:---
out  |payload         |Object            |all groups with all members (object)
out  |.[].artUri      |string            |URI, albumArt  
out  |.[].title       |string            |_SONOS-Playlist_ title
out  |.[].uri         |string            |URI
out  |.[].upnpClass   |string            |upnp class
out  |.[].Id          |string            |object id
out  |.[].processingType|string          |queue or stream

#### household.remove.sonosplaylist

Removes the given _SONOS-Playlist_.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |_SONOS-Playlist_ name
in   |ignoreNotExists |boolean           |if not exist: true

#### household.separate.group

All players in given group (defined by config node or msg.playerName) become standalone players

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### household.separate.stereopair

Separates a stereopair of players.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |_SONOS-Playername_ of the left player

#### household.test.player

Tests whether a player is available. The player in config node should be different to the checked player!

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |_SONOS-Playername_ to be checked
out  |payload         |boolean           |true if available

### Joiner Commands

#### joiner.play.notification

The player leaves the group, plays the given notification (only on that joiner - not on any other members of the group) and then rejoins the group again. The command only works on joiner not on coordinator.

Depending on the required changes this command may take some seconds to complete. During this time there should not be any other commands as they might interfere (solution: queue commands)

Caution: For msg.duration and msg.volume (if string) a strict REGEX check is done and will throw an error.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |object                |URI, content being played as notification  
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |duration        |string-optional       |REGEX check. if exist: overrules the internal calculation for the notification. Format hh:mm:ss. Don't add additional blanks or whitespace.
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

### Player Commands

#### player.adjust.volume

Adjusts volume - base is current volume.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string/number     |corresponding value + (increase), - (decrease). If string then REGEX check!
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |newVolume       |number            | the new volume

#### player.become.standalone

Become standalone player and leaves any group.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### player.get.bass player.get.subgain player.get.treble

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |number            |corresponding value, range -10 to 10

#### player.get.dialoglevel player.get.led player.get.loudness player.get.mutestate player.get.nightmode

Outputs the corresponding value.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional |_SONOS-Playername_, overrules config node player  
out  |payload|string  |on\|off  

#### player.get.buttonlockstate

Outputs the button lock state.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string            | on \| off

#### player.get.batterylevel

Outputs the battery level (only if supported by device)

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |integer           | Battery level, range 0 to 100

#### player.get.properties

Outputs the device properties.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |object           |see below
out  |.playerName     |string           |_SONOS-Playername_ such 'Küche'
out  |.uuid           |string           |player _UUID_ such as 'RINCON_949F3EC13B9901400'
out  |.serialNum      |string           |serial number such as '94-9F-3E-C1-3B-99:8'
out  |.MACAddress     |string           |mac address such as '94:9F:3E:C1:3B:99'
out  |.friendlyName   |string           |friendly name such as '192.168.178.36 - Sonos Beam'
out  |.modelName      |string           |model name such as 'Sonos Beam

and more!

#### player.get.queue

Outputs array of _SONOS-Queue_ items. Each item is an object -see group.get.queue

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### player.get.role

Outputs the current role.

|||||
:--- |:-------------- |:---------------- |:---
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
out  |payload         |string            |standalone \|joiner \|coordinator  
out  |playerName      |string            |_SONOS-Playername_

#### player.get.volume

Outputs the corresponding value.

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player
out  |payload         |number                |volume in range 0 to 100

#### player.join.group

Player (given in config node or msg.playerName) joins the group given by _SONOS-Playername_ in payload.

Recommendation: Use household.create.group, player.become.standalone

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |_SONOS-Playername_ of any player in group to be joined
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### player.leave.group

Player (given in config node or msg.playerName) will leave any group.

Recommendation: Use household.create.group, player.become.standalone

|||||
:--- |:-------------- |:-------------------- |:---
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### player.play.linein

Activates the line in at the given player. If player belongs to group (as joiner) it will leave the group.

|||||
:--- |:-------------- |:-------------------- |:---
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### player.play.avtransport

This command is depreciated as in many cases a uri is not sufficient and metadata is needed.
Please use group.play.queue, player.play.tv, player.playlinein, group.play.tunein, group.play.httpstream instead.

|||||
:--- |:-------------- |:-------------------- |:---
in   |payload         |string                |new avTransport such as: x-rincon-stream:RINCON_5CAAFD00223601400 (last digits: mac + 0 + port)
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |info            |string                | info being shown as station title
in   |artUri          |string                | uri to art/cover
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### player.play.tv

Activates the TV at the given player. If player belongs to group (as joiner) it will leave the group.

|||||
:--- |:-------------- |:-------------------- |:---
in   |volume          |string/number-optional|if exist: new volume in range 0 to 100 on given player. If string then REGEX check!
in   |playerName      |string-optional       |_SONOS-Playername_, overrules config node player

#### player.set.bass player.set.subgain player.set.treble

Sets device properties to the given values.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string/number     |value in range -10 to 10. If string then REGEX check!
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### player.set.dialoglevel player.set.led player.set.loudness player.set.mutestate player.set.nightmode

Set the device property to given payload.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            |on\|off
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### player.set.buttonlockstate

Sets button lock state.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string            | on \| off
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player

#### player.set.volume

Sets the device to the payload value.

|||||
:--- |:-------------- |:---------------- |:---
in   |payload         |string/string     |value in range 0 to 100. If string then REGEX check!
in   |playerName      |string-optional   |_SONOS-Playername_, overrules config node player
