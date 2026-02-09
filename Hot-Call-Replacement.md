# !!! THIS DOCUMENT IS UNDER CONSTRUCTION !!!

# Hot Call Replacement

call replacement enables a NGMS instance to create a new call leg replacing an existing call leg handled by another NGMS instance. This feature can typically be used for hot failover, like if a client application detected that a NGMS instance is no more responding. 

Both NGMS instances should have the same Trunk configuration, because they both access the same equipment in front.

## ReplacementId
NGMS 8+ reports a ReplacementId parameter on XXX-Ringing-XXX and XXX-Connected-XXX.
This identifier contains opaque call replacement information that can be used on another NGMS server to initiate a replacement call leg.

## ReplacedId
NGMS 8+ enables to replace an existing call leg owned by another NGMS 8+.
To proceed, simply create a new outgoing call leg XXX-MakeCall-XXX and provide a ReplacedId parameter containing the identifier reported by the ReplacementId of the call leg to be replaced.

## Additional parameters
In addition to providing the ReplacedId, the equipment initiating the replacing call leg should also provide the same XXX-FromUri-XXX and XXX-ToUri-XXX parameter (XXX-Pay-Attention-To-Direction:From/To-vs-Local/Remote-XXX) than the replaced call leg. Both NGMS SHOULD have exactly the same configuration. If they have exactly the same configuration, the sames XXX-TrunkId-XXX SHOULD also be indicated.

## Call State
The replaced call leg must be in the XXX-Connected-XXX state.

## Trunk Configuration
Both NGMS SHOULD have exactly the same configuration

## Compatibility
The equipment in front of NGMS must support and enable the processing of SIP INVITE Replaces messages.
All versions of NG Media Server and NG Media SBC support SIP INVITE Replaces messages. To enable the processing of SIP INVITE Replaces messages, in the SIP Trunk configuration, enable **Accept Replaces**.

## Other considerations
The replaced call leg is expected to report XXX-connected-XXX within few milliseconds and to take over the audio stream.
Pay attention that only the basic call leg signaling and audio path are reconstructed.
Additional high level processing previously in use must be restarted, like:
- DTMF, Tone generation and detection
- Conferencing
- Recording
- Playback
- ...


## Licensing

Hot Call Replacement requires a HA (High Availability) licence.