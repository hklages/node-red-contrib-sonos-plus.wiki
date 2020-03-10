# Overview

In my opinion one of the best solution for playing a customized text on your SONOS player is [SonosPollytts](https://flows.nodered.org/node/node-red-contrib-sonospollytts). This packages provides all components: 

1. converts text to speech and creates a mp3 file
2. uses a cache to reduce the amount of amazon cloud request
4. serves the local mp3 file to enable the SONOS player to access it
3. queues all request to avoid mixing up notifications
5. plays the notification 

So it is a complete package. 

# Create your own solution

## Prerequsites

1. Get your Amazon AWS credentials (polly read access is needed)

2. Install the following nodeRED packages
   - node-red-contrib-simple-message-queue
   - node-red-contrib-polly-tts 
   - node-red-contrib-fs-ops
   - node-red-contrib-sonos-plus

3. Import the attached flow

4. Enter credentials for polly tts

5. Update the Control Sonos player note with your player

6. Update the set up change nodes with your date (ip address, directories) and start the flow

**CAUTION**
**Caution**
In case you use nodeRED projects and publish them to the internet you should enable encryptions in project settings.
Otherwise your amazon key may be exposed to the internet. 
 



