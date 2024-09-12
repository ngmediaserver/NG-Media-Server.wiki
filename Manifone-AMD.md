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
  | Manifone AMD | `"ca-x-maniterm"` | CPA result is based on Manifone AMD result only.
  | NGMS CA      | `"ca"`            | CPA result is based on NGMS builtin Call Analysis result only.
  | Manifone AMD / NGMS CA | `"ca ca-x-maniterm"` | CPA result is based on Manifone AMD result. However if the AMD result is absent, use NGMS builtin Call Analysis result as a fallback.

## Manifone AMD results:
  | Result            | INVITE Response
  | :---------------- | :-------
  | Human             | 200 OK (CONNECTED) with X-MANITERM-RAMD header
  | Answering Machine | 603 Voicemail detected (DISCONNECTED) with X-MANITERM-RAMD header

## CPA results based on Manifone AMD results
  | CPA Result | AMD Result        | Description
  | :--------- | :---------------- | :----------
  | `"LiveVoice"` | Human          | The CPA Result is notified after the CONNECTED event.
  | `"AnsweringMachine.Recording"` | Answering Machine | The CPA Result is notified before the DISCONNECTED event (and no CONNECTED event is reported).
  | `"Unknown"` |                  | If the call is answered and there was no Manifone AMD result, then if "Manifone AMD" was requested (without fallback to NGMS CA), then a CPA Result "Unknown" is notified immediately after the CONNECTED event.

## SIP Trunk failover
NGMS supports creating Maniterm SIP Trunk and to provide failover addresses to other providers. In this case the type of Call Analysis to perform should be "Manifone AMD / NGMS CA".
