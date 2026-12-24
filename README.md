# Lisa phone

A phone-style web page that calls a voice agent over a WebSocket, using Twilio Media Streams messages (8 kHz mu-law). The agent runs elsewhere; you supply its address and access code. Demo only: the dental office is made up.

## Setup link

    https://simkeyur.github.io/lisa-phone/#url=wss://your-host/phone&passcode=YOUR-PASSCODE

`?url=...&passcode=...` works too, but then the passcode is sent to the web server and can end up in its logs. Either way the page saves both values in this browser and clears them from the address bar.
