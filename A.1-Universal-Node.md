There are 3 major command categories:

* Group: commands are always redirected to the _coordinator_. This means that all other player in this group are impacted as they "follow" the _coordinator_.

* Player: commands are related to specific player properties, for instance volume, loudness, led, mute state and more. Sometimes it is required to be coordinator or a non-coodinator (= joiner) - therefore also these prefix exist.

* Household: commands handle grouping/binding and the SONOS playlists (available on all player)

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: In node-red-contrib-sonos-plus **standalone player** are treated as a group (with size 1)! So you should use the group commands to control standalone player!

![#FF0000](https://placehold.it/12/FF0000?text=+) Important: For all group and player commands there are 2 options to specify the group/player: **2. overrides 1.**
1.  using the config node via ip-address/port or serial number (default)
2. using msg.playerName via the SONOS player name (e. g. kitchen, ...)

### Command Selection - full list see in Excel sheet
Payload can be specified in node dialog field state or as msg.payload.

#### Household (lexical order)

> **household.create.group**: Creates a new group based on payload.

|||||                                                      
:--- |:-------  |:--------- |:--
in  |payload  |string       |comma separated list of _SONOS player names_. First player will become _coordinator_ in that group.
<br>
                                                        
> **household.remove.sonosplaylist**: Removes the specified SONOS playlist 

|||||                            
:--- |:-------  |:--------- |:--         
in   |payload   |string     |SONOS playlist name, case sensitive. It can be looked up in then SONOS app. |                                                                                 
<br>

> **household.separate.group**: All players become standalone players      

#### Group (lexical order)
> **group.play.export**: Plays the content provided in payload

|||||                            
:--- |:-------  |:---------                   |:--                          |
in   |payload   |object                       |content and metadata {uri: string , metaData: string , queue: boolean }  
<br>

> **group.adjust.volume**: Adjusts (plus/minus) the average group volume - uses group volume snapshot  

|||||                            
:--- |:-------  |:--------------------------  |:--                          |
in   |payload   |number/string, -100 ... +100 | volume adjustment - based on the last volume snapshot
<br>

> **group.create.volumesnap**: Creates a new group volume snapshot. That is being used in group.adjust.volume.
<br>

> **group.get.actions**: Gets the available actions of the currently played content.  

|||||                            
:--- |:-------  |:--------------------------  |:--                          |
out  |payload   |string, comma separated list | valid list items see chapter values  
<br>

> **group.get.playbackstate**: Gets current group playback state.  

|||||                            
:--- |:-------  |:--------------------------  |:--                          |
out  |payload   |string                       | valid values see chapter values  
<br>
#### Player (lexical order)
> **player.become.standalone**: Become standalone player and leaves any group.

|||||                            
:--- |:-------  |:--------- |:--   
in   |playerName|           |Sonos player name
<br>

> **coordinator.delegate**: Delegates coordinator role to another player in that group.

|||||                            
:--- |:-------  |:--------- |:--   
in  |payload    |string     |_Sonos player name_ of new _coordinator_
in  |playerName |string     |_Sonos player name_

------------------------

### Excel file with details
![universal](https://user-images.githubusercontent.com/17273119/94992333-a57ca580-0589-11eb-8c37-e913fe2c5128.png)

### Definitions

Text&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;              |Meaning                             
:--------------------|:-------------------------------------------------------------------
_player_             |Any SONOS player. It has a unique ip address, serialnumber and _SONOS player name_
_SONOS player name_  |The SONOS player name being shown in the app, e. g. Kitchen
_group_              | A group is used to play content in sync on all player. I consider a stand alone player as group with one member. A group act almost like a single player.
_coordinator_        | In every group (also when stand alone) there is exactly one coordinator
_joiner_             | All non-coordinator in a group. There are none in a group with 1 player (stand alone player)
_stereopair_          | Two players bind together - each for left/right channel. They act as one player (the other one is hidden)

--------------

### Values (selection)

Type               |Valid values                               
:------------------|:-----------------------------------------------------------------------------------------
Player with TV    |'Sonos Beam'  'Sonos Playbar'  'Sonos Playbase'  'Sonos Arc'
Playback states   |'stopped'  'playing'  'paused'  'transitioning'  'no_media'
Queue modes       |'NORMAL'  'REPEAT_ONE'  'REPEAT_ALL'  'SHUFFLE'  'SHUFFLE_NOREPEAT'  'SHUFFLE_REPEAT_ONE'

--------------

