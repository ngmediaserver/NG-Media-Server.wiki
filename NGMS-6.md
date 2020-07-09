# NGMS 6 (RC2):
NGMS 6 (RC2) puts Data at the heart of Audio and Video services:
* Data must be widely available
* Data must be easily accessible
* Data must be real time

NG Media Server 6 (RC2) is now fully based on a RESTful API managing:
* Communications ([[UCS API]])
* Configuration (Configuration Database)
* Monitoring (Probe)

The RESTful API is designed to be used as well by light web pages running in a web browser and by powerful servers developed with your favorite language and environment.

Efficient resources usage and easy NAT/Firewall traversal for notifications is available using the [[REST over WebSocket]] protocol.

It is the foundation for Cloud Services and Clusters of Servers.

## UCS RESTful API
The [[UCS API]] is the evolution of the Web Services API. It introduces:
* Messages exchanged using the WebSocket standard
* Messages encoded using the JSON standard
* NGMS 6 uses a RESTful architecture as the core of the UCS API.
* NGMS 6 uses the OpenAPI specification to describe the UCS API.

The UCS API can be tested online using the UCS API Tester application at https://ngmediaserver.com/ngmediahub/index.html

## OpenAPI documentation
The UCS API is described using the OpenAPI specification. The documentation can be viewed online at https://ngmediaserver.com/ngmediahub/index.html. The documentation is rendered using Swagger UI, which also enables to test the API.

The URL of the UCS API specifications is https://localhost:5081/ngms/ws/api.json. This is the URL you must provide in Swagger UI and other tools. You should replace localhost:5081 with the address and port of your NG Media Server.
  
Third party tools supporting the OpenAPI specification can be used to view the API documentation and to test the API, like Swagger UI and Postman.
  
## PBX server functionalities

NGMS 6 adds support for specific network-side signaling, enabling NGMS to act as a PBX.

* **HopCounter**
(Call Routing).
The new HopCounter is used with call legs to avoid infinite loops. When an incoming call leg is received (onMakeCall), the received HopCounter is delivered. If it is strictly greater than 0, then a new outgoing call leg can be placed (MakeCall) using the received HopCounter minus 1. If the received HopCounter is 0, a potential infinite loop condition was detected and the incoming call leg should be rejected with Q.850 cause  25 (Exchange routing error), or SIP StatusCode 483 (Too many hops). With SIP, the HopCounter directly maps on the MaxForwards header.
  
* **Call Redirection notification**
(Unified Messaging, Third-Party Voicemail, Automatic Call Distribution, ...).
Outgoing call legs can now be placed (makeCall) with a redirectingUri and a redirectingReason indicating a call redirection. When an incoming call leg is received (newCall), for example from Alice to Bob, it is now possible to create an outgoing call leg to Carol, indicating that the call is from Alice and that the call was redirected by Bob. The redirectingReason is used to indicate the condition that caused the redirection, like on call forwarding (CFB=busy, CFNR=noanswer, CFU=unconditional), call deflection (CD) and other services.
  
* **CallHold notification** 
(Music On Hold services, ...).
Calls put on hold and retrieved from the held state by the remote are now notified (holdCall notification, retrieveCall notification). This allows to provide Music On Hold functionality.
