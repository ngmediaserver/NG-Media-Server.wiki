# WebRTC Auto Reconnect
the WebRTC API (ngmedia_rtc.js) enables to make and receive calls with NG Media SBC. With poor quality network links, the connection with the NG Media SBC may fall.

Starting with ngmedia_rtc.js version 7.4 (BETA), the WebRTC API implements some mechanisms to attempt to resume the connection. The ngmedia_rtc.js version 7.4 (BETA) is backward compatible with earlier 7.x versions of NG Media SBC.

## Automatic Media reconnection (NEW)
the WebRTC API now attempts to automatically reconnect disconnected media streams, this procedure is known as ice restart.

## Automatic WebSocket reconnection (NEW)
the WebRTC API now attempts to automatically reconnect disconnected signaling path with NG Media SBC, 
with callback functions enabling to retrieve updated authorization tokens.

## Automatic RTC Reconnect (NEW)
the WebRTC API now attempts to automatically perform RTC reconnect on connected calls: when RTC reconnect is enabled, the WebRTC API keeps track of the RTC ReconnectId received when the call connected. If the WebSocket link falls, the call is still reported as connected to the WebRTC client application, but behind the scene, the WebRTC API attempts to reconnect the WebSocket and then to reconnect the call with the NG Media SBC, making the reconnection process transparent for the WebRTC client application.

## WebSocket connection reuse (NEW)
in addition, when registering for incoming calls, it is now possible to stay connected once an incoming call was processed, no need to register again.




