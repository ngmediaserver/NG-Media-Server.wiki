# Manifone AMD
Manifone provides Answering Machine Detection (AMD) services on its Maniterm SIP Trunks. In particular, the AMD services are capable to detect that a call reached the voice mailbox of a called party, based on the signaling provided by some mobile phone operators.

Currently, the Maniphone AMD behaves as follow:
* if the call is detected as answered by a **Human**, the call is reported as CONNECTED (with specific information).
* if the call is detected as answered by an **Answering Machine**, the call is reported as DISCONNECTED (with specific information).

NGMS 7.4+ (and NGMS 7.3 with Hotfix build 503+) supports Manifone AMD, as part of the NGMS Call Progress Analysis (CPA) feature.

## Setting up a Maniterm SIP Trunk
Contact Manifone to get a Maniterm SIP Trunk.
No specific configuration is required on the NGMS side, just follow the Maniterm SIP Trunks prerequisites.

## Indicating if Manifone AMD must be requested
When calling on a Maniterm SIP Trunk, you can request on a per call basis if Maniphone AMD must be used.
* **Default**: this let the Maniterm campaign default settings apply (on maniterm.com, in the campaign settings, configure the AMD option). In the MAKECALL request, no specific parameter is needed.
* **Enabled**: request to enable Manifone AMD on the call. In the MAKECALL request, add the following parameter: `"AdditionalHeader": "X-MANITERM-AMD: 1"`
* **Disabled**: request to disable Manifone AMD on the call. In the MAKECALL request, add the following parameter: `"AdditionalHeader": "X-MANITERM-AMD: 0"`

## Indicating the types of Call Analysis to perform
When Call Analysis is requested, you can request that NGMS returns a CPA result based on the following types:
* **Manifone AMD response** only: in the MAKECALL request, add the following parameter: `"Events": "ca-x-maniterm"`
* **NGMS builtin Call Analysis** only: in the MAKECALL request, add the following parameter: `"Events": "ca"`
* **Manifone AMD response with fallback to NGMS builtin Call Analysis** (if there is no Manifone AMD response): in the MAKECALL request, add the following parameter: `"Events": "ca ca-x-maniterm"`

## CPA results with Manifone AMD
* on **Human** detection by Manifone AMD, `"CPA": "LiveVoice"` is reported after the CONNECTED event.
* on **Answering Machine** detection by Manifone AMD, `"CPA": "AnsweringMachine.Recording"` is reported before the DISCONNECTED event, this is a specific behavior with Manifone AMD (which hangs up the call).
* if the call is answere and there was no Manifone AMD result, if only **Manifone AMD response** was requested then `"CPA": "Unknown"` is reported after the CONNECTED event, indicating that the result could not be determined.

## SIP Trunk failover
NGMS supports creating Maniterm SIP Trunk and to provide failover addresses to other providers in the case of Maniterm SIP Trunk being temporarily out of service. In this case **Manifone AMD response with fallback to NGMS builtin Call Analysis** should be used.
