There are 2  command categories:

* mysons: commands are related to My Sonos favorites. 

* library: commands are related to the Music Library.


### Commands (only a selection - full list see in Excel sheet)

> **mysonos.get.items**: Outputs an array of all My Sonos items. Each items is an object. 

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
<br>

> **mysonos.export.item**: Outputs on specific item. The data can be used with Universal node `group.play.export` to play that item.

|||||                                                      
:--- |:-------  |:--------- |:--
in   |payload  |string  | search string being used to identify the My Sonos item - field title.
out  |payload  |array of objects  | Each item is object (see above)
out  |uri | string | uri, can be used together with payload.metadata to play that item
out  |metadata | string | metadata, <DIDL-Lite>: provides additional information
out  |radioId| string | in case of TuneIn station it is the TuneIn radio id

> **mysonos.stream.item** and **mysonos.queue.item** are shortcuts and play the select item immediately. Disadvantage is that you have to choose the right command.

Recommendation: Use **mysonos.export.item**.


**library.**    |Description                                                                |Payload
:--------------|:--------------------------------------------------------------------------|:----------------------------------------------------------------
get.playlists  | outputs all Music library playlists                                       | - input none<br>- output, array of objects 
export.playlist| outputs data of the specified playlist to be used in Universal node | - input, string: search string for My Sonos item title <br>- output, array of objects  

### List of commands (default mode)
![mySonos command list](https://user-images.githubusercontent.com/17273119/83762228-9a674680-a677-11ea-885b-29d131c04c0f.png)
