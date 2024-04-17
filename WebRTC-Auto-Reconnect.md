# THIS IS A BETA FEATURE

the WebRTC API (ngmedia_rtc.js) enables to make and receive calls with NG Media SBC. With poor quality network links, the connection with the NG Media SBC may fall.

Starting with ngmedia_rtc.js version 7.4 (BETA), the WebRTC API implements some mechanisms to attempt to resume the connection. The ngmedia_rtc.js version 7.4 (BETA) is backward compatible with earlier 7.x versions of NG Media SBC.

## Automatic Media reconnection (NEW)
the WebRTC API now attempts to automatically restart disconnected media streams, this procedure is known as ice restart.

## Automatic WebSocket reconnection (NEW)
the WebRTC API now attempts to automatically connect back to NG Media SBC when a signaling WebSockets gets disconnected. 
As new authorization tokens are required, callback functions must be set to enable the API to request for up to date authorization tokens.

************************************************************************
*********************** To enable RTC Reconnect, ...

## Automatic RTC Reconnect (NEW)
the WebRTC API now attempts to automatically perform RTC reconnect on connected calls: when RTC reconnect is enabled, the WebRTC API keeps track of the ReconnectId sent by the server upon call connection. If the WebSocket link then falls, the call is still reported as connected to the WebRTC client application, but behind the scene, the WebRTC API attempts to reconnect the WebSocket and then to reconnect the call with the NG Media SBC, making this a transparent process for the WebRTC client application.

************************************************************************
*********************** To enable RTC Reconnect, ...

## WebSocket connection reuse (NEW)
in addition, when registering for incoming calls, it is now possible to stay connected once an incoming call was processed, no need to register again.

************************************************************************
*********************** To enable RTC Reconnect, ...



