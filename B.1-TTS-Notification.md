# Overview

In my opiniot one of the best solution for playing a customized text on your SONOS player is [SonosPollytts](https://flows.nodered.org/node/node-red-contrib-sonospollytts). This packages provides all components: 
1. convert text to speech and creates a mp3 file
2. uses a cache to avoid amazon cloud request
4. serves the local to enable the SONOS player to access it
3. queues all request to avoid mixing up notifications
5. plays the notification 

So it is a complete package. What it 