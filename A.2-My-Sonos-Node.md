There are 2  command categories:

* My Sonos: commands are related to My Sonos favorites. 

* Music Library: commands are related to the Music Library.


### Command Selection - full list see in Excel sheet

**mysonos.**    |Description                                                   |Payload
:--------------|:----------------------------------------------------------------------|:--------------------------------------------------------------------
get.items      | outputs all My Sonos items                                            | - input none<br>- output, array of objects                                                                 
export.item    | outputs data of the specified item to be used in Universal node| - input, string: search string for My Sonos item title <br>- output object: uri, metaData, queue 

**library-**    |Description                                                                |Payload
:--------------|:--------------------------------------------------------------------------|:----------------------------------------------------------------
get.playlists  | outputs all Music library playlists                                       | - input none<br>- output, array of objects 
export.playlist| outputs data of the specified playlist to be used in Universal node | - input, string: search string for My Sonos item title <br>- output, array of objects  

### List of commands (default mode)
![mySonos command list](https://user-images.githubusercontent.com/17273119/83762228-9a674680-a677-11ea-885b-29d131c04c0f.png)
