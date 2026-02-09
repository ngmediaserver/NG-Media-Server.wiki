# !!! THIS DOCUMENT IS UNDER CONSTRUCTION !!!

# Hot Call Replacement

call replacement enables a NGMS #2 to replace an existing call leg handled by another NGMS #1. This feature can typically be used for hot failover, like if a client application detected that a NGMS #1 server is no more responding. This features requires that the equipment in front of the NGMS enables the processing of SIP INVITE Replaces messages.

As the NGMS #2 needs to contact the same equipment in front of the NGMS #1, NGMS#2 should have the same Trunk configuration than the NGMS#1.

## ReplacementId
NGMS 8+ reports a ReplacementId parameter on XXX-Ringing-XXX and XXX-Connected-XXX.
This opaque identifier can be used on another NGMS server to initiate a replacement call leg.

## ReplacedId
NGMS 8+ enables to replace an existing call leg owned by another NGMS 8+.
To proceed, simply create a new outgoing call leg XXX-MakeCall-XXX and provide a ReplacedId parameter containing the opaque identifier reported by the ReplacementId of the call leg to be replaced.




## Licensing

Hot Call Replacement requires a HA (High Availability) licence.