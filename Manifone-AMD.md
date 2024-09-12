# Manifone AMD
Manifone provides Answering Machine Detection (AMD) services on its Maniterm SIP Trunks.

In particular, the AMD services are capable to detect if a call reached the voice mailbox of the called party, based on the signaling provided by some mobile phone operators.

NGMS 7.4+ (more precisely NGMS 7.3 with Hotfix build 536+) supports Manifone AMD, as part of the NGMS Call Progress Analysis (CPA) feature.

## Setting up a Maniterm SIP Trunk
Contact Manifone to get a Maniterm SIP Trunk.

No specific configuration is required on the NGMS side, just follow the Maniterm SIP Trunk prerequisites.

## Indicating if Manifone AMD must be requested
When calling on a Maniterm SIP Trunk, you can specify on a per call basis if the Maniphone AMD must be enabled or disabled, using the optional AdditionalHeader parameter in the MAKECALL request:
  | Request     | AdditionalHeader | Description
  | :---------- | :--------------- | :----------
  | Default	|                  | use the settings configured on the maniterm.com side (see the AMD option in the campaigns). This is the default mode.
  | Enabled     | `"X-MANITERM-AMD: 1"` | request to enable Maniphone AMD on the call.
  | Disabled    | `"X-MANITERM-AMD: 0"` | request to disable Maniphone AMD on the call.

## Indicating the types of Call Analysis to perform
When Call Analysis is requested, you can specify the types of detection performed, using the Events parameter in the MAKECALL request:
  | Type         | Events            | Description
  | :----------- | :---------------- | :----------
  | Manifone AMD | `"ca-x-maniterm"` | CPA result is based on Manifone AMD detection only
  | NGMS CA      | `"ca"`            | CPA result is based on NGMS builtin Call Analysis only
  | Manifone AMD / NGMS CA | `"ca ca-x-maniterm"` | CPA result is based on Manifone AMD detection. However if Manifone AMD detection result is absent, use NGMS builtin Call Analysis as a fallback.

* **** only: in the MAKECALL request, add the following parameter: `"Events": "ca-x-maniterm"`
* **NGMS builtin Call Analysis** only: in the MAKECALL request, add the following parameter: `"Events": "ca"`
* **Manifone AMD response with fallback to NGMS builtin Call Analysis** (if there is no Manifone AMD response): in the MAKECALL request, add the following parameter: `"Events": "ca ca-x-maniterm"`

## Manifone AMD results:
* if the call is detected as answered by a **Human**, the call is reported as CONNECTED (with specific information).
* if the call is detected as answered by an **Answering Machine**, the call is reported as DISCONNECTED (with specific information).

## CPA results based on Manifone AMD
* on **Human** detection by Manifone AMD, `"CPA": "LiveVoice"` is reported after the CONNECTED event.
* on **Answering Machine** detection by Manifone AMD, `"CPA": "AnsweringMachine.Recording"` is reported before the DISCONNECTED event, this is a specific behavior with Manifone AMD (which hangs up the call).
* if the call is answere and there was no Manifone AMD result, if only **Manifone AMD response** was requested then `"CPA": "Unknown"` is reported after the CONNECTED event, indicating that the result could not be determined.

## SIP Trunk failover
NGMS supports creating Maniterm SIP Trunk and to provide failover addresses to other providers in the case of Maniterm SIP Trunk being temporarily out of service. In this case **Manifone AMD response with fallback to NGMS builtin Call Analysis** should be used.
