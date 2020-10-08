There are 2  command categories:

* mysonos: commands are related to My Sonos favorites (see the My Sonos tab - a star - in your SONOS app)

* library: commands are related to the Music Library, usually hosted on a NAS server in you local network. It has to be made accessable with the help of your SONOS app.


### Commands (only a selection - full list see in Excel sheet)

#### **mysonos.get.items**
Outputs an array of all My Sonos items. Each items is an object. 

|||||                                                      
:--- |:-------  |:--------- |:--
out  |payload  |array of objects  | Each item is object (see above)
out  |title | string | item title  means name
out  |albumArt | string | link to album art/ station logo ...
out  |uri | string | uri, can be used together with payload.metadata to play that item
out  |metadata | string | metadata, <DIDL-Lite>: provides additional information
out  |sid| string | service provider id to identify the service
out  |upnpClass| string | can be used for further processing of uri
out  |processingType| string | either 'stream' or 'queue' - used for further processing of uri
out  |radioId| string | in case of TuneIn station it is the TuneIn radio id

#### **mysonos.export.item**
Outputs a specific item. The data work together with Universal node `group.play.export`.

|||||                                                      
:--- |:-------  |:--------- |:--
in   |payload  |string  | search string being used to identify the My Sonos item - field title.
out  |payload  |array of objects  | Each item is object (see above)
out  |uri | string | uri, can be used together with payload.metadata to play that item
out  |metadata | string | metadata, <DIDL-Lite>: provides additional information
out  |queue   | boolean | is true if queue ist use

#### **mysonos.stream.item** and **mysonos.queue.item**
 are shortcuts and play the selected item immediately. Disadvantage is that you have to choose the right command. Recommendation: Use **mysonos.export.item**

#### **library.get.playlists**
Outputs an array of all Music library playlists. Each playlist is an object. 

|||||                                                      
:--- |:-------  |:--------- |:--
out  |payload  |array of objects  | Each item is an object/ playlist (see above)
out  |id | string | playlist id
out  |parentID| string | parent id - usually playlist
out  |title | string | playlist title means name
out  |artist | string | artist if available
out  |album | string | artist if available
out  |albumArtURI| string | link to album art/ station logo ... if available
out  |uri | string | uri, can be used together with payload.metadata to play that item

#### **library.export.item**
Outputs a specific playlist. The data work together with Universal node `group.play.export`.

|||||                                                      
:--- |:-------  |:--------- |:--
in   |payload  |string  | search string being used to identify the Music Library playlist - field title.
out  |payload  |array of objects  | Each item is object (see above)
out  |uri | string | uri, can be used together with payload.metadata to play that item
out  |metadata | string | metadata, <DIDL-Lite>: provides additional information
out  |queue | boolean | usually true as playlists have to be queued

#### **library.queue.item**
is a shortcuts and queues the selected playlist immediately. Recommendation: Use **mysonos.export.item**

### List of commands (default mode)
![mySonos command list](https://user-images.githubusercontent.com/17273119/83762228-9a674680-a677-11ea-885b-29d131c04c0f.png)
