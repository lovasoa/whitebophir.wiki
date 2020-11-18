# WBO-Jitsi integration

You can setup your [Jitsi Meet](https://meet.jit.si/) instance to be able to use WBO whiteboards right inside your Jitsi video conferences.
For more information on how to do so, see [jitsi/jitsi-meet#5295](https://github.com/jitsi/jitsi-meet/issues/5295).

## Setup
This setup is based on the normal [etherpad integration of Jitsi](https://github.com/jitsi/jitsi-meet/wiki/Etherpad-addition-example). It needs Etherpad to be installed and the plugin ep_whiteboard to be enabled through the web UI or by running `npm install ep_whiteboard` in your etherpad-lite program folder.

After installing the ep_whiteboard plugin add this to your etherpad configuration (`settings.json`)
```json
    "ep_whiteboard":{
        "host": "wbo_host.tld"
    }
```

## Screenshots

Mobile | Desktop
---|---
![wbo jitsi mobile](https://user-images.githubusercontent.com/6527744/86601209-51215400-bfa1-11ea-90b9-b662362c019e.png) | ![JITSI WBO screenshot](https://user-images.githubusercontent.com/6527744/86601123-38b13980-bfa1-11ea-9e6e-ba36c29080f7.png)