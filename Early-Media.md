# Early Media
early media enables to carry call progress tones and operator announcements before a call is connected. Early media is typically delivered by server-side components, like by the PSTN or a PBX. Client-side equipment, like SIP Phones, will typically not deliver Early media ; in the absence of early media reception, typically the calling phone will generate a local ringing tone for the caller.

Client-side early media (reception of early media) is supported since v4. Server-side early media (sending of early media) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages.
Progress message typically notify of the presence of early media when the call is not alerting. This is the case for example when you receive an announcement like "the number you have dialed does not exist".
At the UCS API level, sending of a progress message XXX, reception of a progress message XXX.
Note that progress is not reported as a specific State.
At the SIP level, progress messages are reported using the "183 Session Progress" message.
Such message 
ToDo.

## accept message
ToDo.

## EarlyMedia parameter
ToDo.

## CPA
ToDo.

## Conference (LineInterconnect)
