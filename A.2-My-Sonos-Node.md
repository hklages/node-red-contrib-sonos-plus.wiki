## Overview

There are 2  command categories:

* mysonos: commands are related to My Sonos favorites (see the My Sonos tab - a star - in your SONOS app)

* library: commands are related to the _Music-Library_, usually hosted on a NAS server in you local network. It has to be made accessible with SONOS app.

## Commands

### My Sonos Commands

#### mysonos.export.item

Please use instead universal node: group.play.mysonos!

Outputs a specific item - first one matching search string. The data work together with Universal node `group.play.export`.

|||||
:--- |:----------- |:--------------- |:---
in   |payload      |string           |search string to identify the My Sonos item - field title
out  |payload      |array of object  |Each item is object (see above)
out  |.uri         |string           |URI, can be used together with payload.metadata to play that item
out  |.metadata    |string           |metadata, \<DIDL-Lite\>: provides additional information
out  |.queue       |boolean          |true means SONOS-Queue ist being used

#### mysonos.get.items

Outputs an array of all My Sonos items. Each items is an object.

|||||
:--- |:---------------- |:----------------- |:---
out  |payload           |array of objects   |Each item is object (see above)
out  |.[].id            |string             |object id
out  |.[].title         |string             |item title
out  |.[].artist        |string             |item artist (if available)
out  |.[].album         |string             |item album (if available)
out  |.[].uri           |string             |URI, content
out  |.[].artUri        |string             |URI, album art - cover page, station logo, ...
out  |.[].metadata      |string             |metadata, \<DIDL-Lite\>: provides additional information
out  |.[].sid           |string             |Music service provider id to identify the service
out  |.[].serviceName   |string             |Music service provider name
out  |.[].upnpClass     |string             |can be used for further processing of URI
out  |.[].processingType|string             |either 'stream' or 'queue' - used for further processing of URI
out  |.[].radioId       |string             |if item is TuneIn station: TuneIn radio id

#### mysonos.stream.item and mysonos.queue.item

both are shortcuts and play the selected item. Disadvantage is that you have to choose the right command. Recommendation: Use **mysonos.export.item**

### Music-Library Commands

#### library.export.album, library.export.playlist, library.export.track

Please use instead universal node: group.play.library.album|playlist|track!

Outputs album/playlist/track object - first one matching search string. The data work together with Universal node `group.play.export`.

|||||
:--- |:-------------- |:----------------- |:---
in   |payload         |string             |search string to identify the album - field title
out  |payload         |objects            |see beneath
out  |.uri            |string             |URI, can be used together with payload.metadata to play that item
out  |.metadata       |string             |metadata, \<DIDL-Lite\>: provides additional information
out  |.queue          |boolean            |true means SONOS-Queue ist being used

#### library.get.albums

Outputs array of all albums. Optionally you can specify a search string to reduce the output.
Search is fuzzy - for example: Ö will provide the Album named Ö from Herbert Grönemeyer first but will also provide all albums in your library.
Currently a maximum of 999 albums is provides.

|||||
:--- |:---------------- |:-----------------        |:---
in   |searchTitle       |string - optional         |search string to identify the albums - field title
in   |requestedCount    |string, number - optional |maximum number of albums being provided, default is 100
out  |payload           |array of objects          |see beneath
out  |.[].id            |string                    |object id
out  |.[].uri           |string                    |URI, can be used together with payload.metadata to play that item
out  |.[].metadata      |string                    |metadata, \<DIDL-Lite\>: provides additional information
out  |.[].queue         |boolean                   |is true if queue ist use
out  |.[].title         |string                    |album title
out  |.[].artist        |string                    |artist
out  |.[].sid           |string                    |Music service provider id to identify the service
out  |.[].serviceName   |string                    |Music service provider name
out  |.[].artUri        |string                    |art uri
out  |.[].processingType|string                    |either 'stream' or 'queue' - used for further processing of URI

#### library.get.playlists

Outputs an array of all _Music-Library_ playlists. Each playlist is an object.

|||||
:--- |:-------------- |:----------------- |:---
in   |requestedCount  |number             |size of retrieved playlists. Default is 200
out  |payload         |array of objects   |Each item is an object/ playlist (see above)
out  |.[].id          |string             |playlist id
out  |.[].title       |string             |playlist title
out  |.[].artist      |string             |artist if available
out  |.[].album       |string             |artist if available
out  |.[].artUri      |string             |URI, album art - cover page, ...
out  |.[].uri         |string             |URI, content
out  |.[].sid           |string             |Music service provider id to identify the service
out  |.[].serviceName   |string             |Music service provider name
out  |.[].metadata    |string             |metadata, \<DIDL-Lite\>: provides additional information
out  |.[].processingType|string           |either 'stream' or 'queue' - used for further processing of URI

#### library.queue.item

is a shortcut and queues the selected playlist. Recommendation: Use **mysonos.export.item**
