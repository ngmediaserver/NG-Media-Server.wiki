# $\textcolor{red}{This\ documentation\ is\ under\ construction}$

# Early Media
early media enables to carry call progress tones and announcements in the RTP before a call is connected. Early media is typically sent by server-side equipment, like by the PSTN or a PBX. Client-side equipment, like SIP Phones, will typically not send early media. In the absence of early media reception, a phone will typically generate a ringing tone to the caller for convenience.

Client-side early media (reception of RTP before a call is connected) is supported since v4. Server-side early media (sending of RTP before a call is connected) requires NGMS 7.4 or higher.

## progress message
NGMS 7.4+ enables to send and report progress messages (SIP 183 Session Progress).

Progress messages notify the presence of early media when the call is not alerting. This is the case for example when you receive an announcement like "the number you have dialed does not exist". Currently, NGMS will report a progress message on the reception of the first 183 Session Progress message containing SDP.

Note that progress messages currently do not report a specific state.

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
NGMS 7.4+ enables to request and report the presence of early media during the call establishments.
* On message sending:
  The parameter EarlyMedia with the value true indicates the start of early media sending. This parameter is typically set on outgoing calls, on the sending of a progress or an accept message. Once started, early message sending continues until
* On message reception:
  The parameter EarlyMedia with the value true indicates the start of early media reception. This parameter is typically reported on incoming calls, on the reception of a progress or an accept message.


## CPA
ToDo.

## Conference (LineInterconnect)
ToDo.
