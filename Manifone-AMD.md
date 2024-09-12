# Manifone AMD
early media enables to carry call progress tones and announcements before a call is connected. Early media is typically sent by server-side equipment, like by the PSTN or a PBX. Client-side equipment, like SIP Phones, will typically not send early media. In the absence of early media reception, a phone will typically generate a ringing tone to the caller for convenience.

Client-side early media (reception of RTP before a call is connected) is supported since v4. Server-side early media (sending of RTP before a call is connected) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages (SIP 183 Session Progress).
