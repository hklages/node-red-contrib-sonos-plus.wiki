There are 2  command categories:

* mysons: commands are related to My Sonos favorites. 

* library: commands are related to the Music Library.


### Command Selection - full list see in Excel sheet

**mysonos.get.items**: Outputs an array of all My Sonos items. Each items is an object. 
|||||                                                      
:--- |:-------  |:--------- |:--
out  |payload  |array of objects  | Each item is object (see above)
out  |payload.title | string | item title  means name
out  |payload.albumArt | string | link to album art/ station logo ...
out  |payload.uri | string | uri, can be used together with payload.metadata to play that item
out  |payload.metadata | string | metadata, <DIDL-Lite>: provides additional information
out  |payload.sid| string | service provider id to identify the service
out  |payload.upnpClass| string | can be used for further processing of uri
out  |payload.processingType| string | either 'stream' or 'queue' - used for further processing of uri
out  |payload.radioId| string | in case of TuneIn station it is the TuneIn radio id
<br>

**mysonos.**    |Description                                                   |Payload
:--------------|:----------------------------------------------------------------------|:---------------------------------------------------------------                                                               
export.item    | outputs data of the specified item to be used in Universal node| - input, string: search string for My Sonos item title <br>- output object: uri, metaData, queue 

**library.**    |Description                                                                |Payload
:--------------|:--------------------------------------------------------------------------|:----------------------------------------------------------------
get.playlists  | outputs all Music library playlists                                       | - input none<br>- output, array of objects 
export.playlist| outputs data of the specified playlist to be used in Universal node | - input, string: search string for My Sonos item title <br>- output, array of objects  

### List of commands (default mode)
![mySonos command list](https://user-images.githubusercontent.com/17273119/83762228-9a674680-a677-11ea-885b-29d131c04c0f.png)
