# Early Media
early media enables to carry call progress tones and operator announcements before a call is connected. Early media is typically delivered by server-side components, like by the PSTN or a PBX. Client-side equipment, like SIP Phones, will typically not deliver Early media ; in the absence of early media reception, typically the calling phone will generate a local ringing tone to the caller.

Client-side early media (reception of early media) is supported since v4. Server-side early media (sending of early media) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages.
Progress messages notify of the presence of early media when the call is not alerting. This is the case for example when you receive an announcement like "the number you have dialed does not exist".
At the UCS API level, sending of a progress message XXX, reception of a progress message XXX.
Note that progress is not reported as representing a specific State.
At the SIP level, progress messages are reported using the "183 Session Progress" message.
Currently, NGMS will report a progress on the reception of the first 183 Session Progress message containing a SDP and if the call is not alerting yet.

## accept message
Accept messages notify that the called user has been reached and that his phone is now alerting (ringing).
Accept messages may or may not report the presence of Early Media.
At the SIP level, accept messages are reported using the "180 Ringing" message.

* At the USC API level, when sending an accept, the parameter EarlyMedia can be used to indicate to start the sending of early media. When not provided, the default value false is used.

## EarlyMedia parameter
ToDo.

## CPA
ToDo.

## Conference (LineInterconnect)
