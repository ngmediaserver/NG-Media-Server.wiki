# Hot Call Replacement

call replacement enables a NGMS instance to create a call leg replacing a call leg handled by another NGMS instance. This feature can typically be used for hot failover, like if a client application detected that a NGMS instance is no more responding. 

Both NGMS instances should have the same Trunk configuration, because they both access the same equipment in front.

## ReplacementId
NGMS 8+ reports a ReplacementId parameter. This identifier contains opaque call replacement information that can be used on another NGMS server to initiate a replacement call leg.
The ReplacementId is reported on the connected state (on op answer or answerAck). [note: in the future the delivered state may be supported too].
Once connected, the ReplacementId will change if the call gets replaced by the opposite side (on op transfer).

As a generic rule, simply pay attention to the ReplacementId that can be set or updated on any message (whether on a new call ```<< POST``` or on a call update ```<< PATCH```).

  &lt;&lt; Sample notification of ReplacementId:
  ```javascript
  { "method":"PATCH", "path":"/calls/-2", "body": { "Op":"answerAck", "State":"connected", "ReplacementId":"abcdef..."} }
  { "method":"PATCH", "path":"/calls/-6", "body": { "Op":"transfer", "RedirectedUri":"sip:3001@192.168.1.201", "RedirectedReason":"transfer", "ReplacementId":"zyxwvu..."}}
  ```

## ReplacedId
To replace an existing call leg owned by another NGMS 8+, simply create a new outgoing call leg (send a MakeCall = POST /calls) and provide a ReplacedId parameter containing the identifier reported by the ReplacementId of the call leg to be replaced.

  &gt;&gt; Sample request to make a replacement call leg:
  ```javascript
  { "method":"POST", "path":"/calls", "body": { "ReplacedId":"abcdef..." } }
  ```

## Additional parameters
In addition to providing the ReplacedId, the equipment initiating the replacing call leg should also provide the same XXX-FromUri-XXX and XXX-ToUri-XXX parameter (XXX-Pay-Attention-To-Direction:From/To-vs-Local/Remote-XXX) than the replaced call leg. Both NGMS SHOULD have exactly the same configuration. If they have exactly the same configuration, the sames XXX-TrunkId-XXX SHOULD also be indicated.

## Call State
The replaced call leg must be in the connected state.

## Trunk Configuration
Both NGMS SHOULD have exactly the same configuration

## Compatibility
The equipment in front of NGMS must support and enable the processing of SIP Replaces headers.
An equipment not supporting or enabling Replaces headers may process the replacement call leg as a new ordinary call leg.
All versions of NG Media Server and NG Media SBC support SIP Replaces headers ; to enable the processing of SIP Replaces headers, in the SIP Trunk configuration, enable **Accept Replaces**.

## Other considerations
The replaced call leg is expected to report a connected state within few milliseconds and to take over the audio stream.
Pay attention that only the basic call leg signaling and audio path are reconstructed.
Additional high level processing in force on the replaced call must be restarted (or resumed) on the replacing call, like:
- DTMF, Tone generation and detection
- Conferencing
- Recording
- Playback
- ...


## Related features
Solutions providing global Hot Call Replacement typically also rely on:
- Q850 Cause Location: to detect if a disconnect request was sent by the remote user, or by an intermediate equipment. Once a call is established, if the disconnect request is sent by an intermediate equipment (in other words, not by the local user and not by the remote user), this indicates an abnormal call termination and hot call failover may be applied.
- Call direction: as a guideline, to avoid call leg replacement collisions and to reuse the same routing strategies, Hot Call Replacement should be initiated from the calling side to the called side, so on the outgoing call leg. At least this is the strategy adopted internally between the NG Media components. For calls originating from third party SIP Trunk, the UCS based application should also initiate Hot Call Replacement on those incoming calls, because the UCS based application wants to select the NGMS on which to make the replacing call (⚠️⚠️⚠️ TODO; clarify this, see also what to do with inbound replacement call ?! this is not the strategy ...).

## Licensing

Hot Call Replacement requires a HA (High Availability) licence.