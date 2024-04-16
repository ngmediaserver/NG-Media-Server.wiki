# Early Media
early media enables to carry call progress tones and operator announcements before a call is connected. Early media is typically delivered by server-side components, like by the PSTN or a PBX. For example two client-side equipment, like 2 SIP Phones, will typically not deliver Early media to each other ; in the absence of early media, typically phones will deliver a ringback tone synthsized by the calling phone itself.

Client-side early media (reception of early media) is supported since v4. Server-side early media (sending of early media) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages.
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
