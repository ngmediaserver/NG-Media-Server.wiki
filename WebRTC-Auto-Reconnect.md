# WebRTC Auto Reconnect
early media enables to carry call progress tones and announcements before a call is connected. Early media is typically sent by server-side equipment, like by the PSTN or a PBX. Client-side equipment, like SIP Phones, will typically not send early media. In the absence of early media reception, a phone will typically generate a ringing tone to the caller for convenience.

Client-side early media (reception of RTP before a call is connected) is supported since v4. Server-side early media (sending of RTP before a call is connected) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages (SIP 183 Session Progress).

Progress messages notify the presence of early media when the call is not alerting. This occurs for example when you receive an announcement like "the number you have dialed does not exist". Currently, NGMS will report a progress message on the reception of the first 183 Session Progress message 