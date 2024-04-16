# $\textcolor{red}{This\ documentation\ is\ under\ construction}$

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

* UCS API level - sending: when sending a progress message, the parameter EarlyMedia must be used to indicate to start the sending of early media. When not provided, the default value false is used. Currently, the value false may not be authorized on production platform (as it is not standard with SIP).

  &gt;&gt; Sample request to send progress with EarlyMedia :
  ```javascript
  { "method":"POST", "path":"/calls/{callId}/progress", "body": {} }
  ```

* UCS API level - receiving: when receiving a progress message, the parameter EarlyMedia indicates the start of the reception of early media. The value false may not be reported on production platform (as it is not standard) : progress messages received without early media at the SIP level may not be reported at the UCS API level.

  << Sample notification of progress reception with EarlyMedia :

  ```javascript
  { "method":"POST", "path":"/calls/{callId}/progress", "body": { "Op": "progress", "EarlyMedia": true } }
  ```

## accept message
Accept messages notify that the called user has been reached and that his phone is now alerting (ringing).
NGMS 7.4+ enables to request and report the presence of Early Media in accept messages.
At the SIP level, accept messages are reported using the "180 Ringing" message.

* UCS API level - sending: when sending an accept message, the parameter EarlyMedia can be used to indicate to start the sending of early media. When not provided, the default value false is used. If a progress message was previously sent, the early media will continue.

  &gt;&gt; Sample request to send progress with EarlyMedia :

  ```javascript
  { "method":"POST", "path":"/calls/{callId}/accept", "body": { "EarlyMedia": true } }
  ```

* UCS API level - receiving: when receiving an accept message, the parameter EarlyMedia indicates the start of the reception of early media. Note that this parameter may be undefined if a previous progress message was reported with EarlyMedia set to true.

  << Sample notification of accept reception with EarlyMedia :

  ```javascript
  { "method":"POST", "path":"/calls/{callId}/accept", "body": { "Op": "accept", "State": "delivered", "EarlyMedia": true } }
  ```

## EarlyMedia parameter
NGMS 7.4+ enables to request and report the presence of early media in the progress and accept messages.
* With message sending:
  * Progress messages are typically used nowadays to report early media, so the parameter EarlyMedia set to true must be provided when sending a progress messages.
  * Alert messages may or may not be used to deliver EarlyMedia. EarlyMedia 
* With message reception:
  * The parameter EarlyMedia with the value true indicates the start of early media reception on an incoming call. This parameter can typically be reported on progress and accept messages.


## CPA
ToDo.

## Conference (LineInterconnect)
ToDo.
