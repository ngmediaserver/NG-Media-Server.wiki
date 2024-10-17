# Manifone AMD
Manifone provides Answering Machine Detection (AMD) services on its Maniterm SIP Trunks.

In particular, the AMD services are able to detect if a call reached the voice mailbox of the called party, based on the signaling provided by some mobile phone operators.

NGMS 7.4+ (more precisely NGMS 7.3 with Hotfix build 536+) supports Manifone AMD, as part of the NGMS Call Progress Analysis (CPA) feature.

## Setting up a Maniterm SIP Trunk
Contact Manifone to get a Maniterm SIP Trunk.

* On the NGMS side, no specific configuration is required, just follow the Maniterm SIP Trunk prerequisites (which may support only Transport UDP and may not support SRTP)

* On the maniterm.com side, in the Campaigns settings you MUST enable the "Feedback AMD" option. You SHOULD also enable by default the "Activate A.M.D" option, but this is not mendatory if the Communication Application explicitly enables AMD by sending the AdditionalHeader "X-MANITERM-AMD: 1".

## Indicating if Manifone AMD must be requested
When calling on a Maniterm SIP Trunk, you can specify on a per call basis if the Maniphone AMD must be enabled or disabled or if maniterm.com settings should apply, using the optional AdditionalHeader parameter in the MAKECALL request:
  | AdditionalHeader      | Request  | Description
  | :-------------------- | :------- | :----------
  |                       | Default  | use the settings configured on the maniterm.com side (see the AMD option in the campaigns). This is the default mode.
  | `"X-MANITERM-AMD: 1"` | Enabled  | request to enable Maniphone AMD on the call.
  | `"X-MANITERM-AMD: 0"` | Disabled | request to disable Maniphone AMD on the call.

## Indicating the types of Call Analysis (CA) to perform
When Call Analysis is requested, you can specify the types of detection to perform, using the Events parameter in the MAKECALL request:
  | Events               | Types             | Description
  | :------------------- | :---------------- | :----------
  | `"ca-x-maniterm"`    | Manifone AMD      | CPA result is based on Manifone AMD result only.
  | `"ca"`               | NGMS CA           | CPA result is based on NGMS builtin Call Analysis result only.
  | `"ca ca-x-maniterm"` | Manifone AMD / NGMS CA | CPA result is based on Manifone AMD result. However if the AMD result is absent, use NGMS builtin Call Analysis result as a fallback.

## Manifone AMD results
With AMD enabled, Manifone basically replies that the call was answered (200 OK) when a Human was detected, or that the call was rejected with StatusCode 603 (Voicemail detected) when a voice mailbox was reached, or that the call was rejected for another reason when the call was truly rejected.
  | Result            | INVITE Response
  | :---------------- | :-------
  | Human             | 200 OK (CONNECTED) with X-MANITERM-RAMD header
  | Answering Machine | 603 Voicemail detected (DISCONNECTED) with X-MANITERM-RAMD header

Beware of Manifone call setup signaling that does not fully reflect the reality: 
* 200 OK (CONNECTED) may not reflect the exact second when the call was answered by the remote (in the case of AMD on landline phone numbers). This consideration may apply to CDR for example: application CDR connection time may deviate by few seconds from telecom operator CDR for example.
* 603 Voicemail detected (DISCONNECTED) reflects that the call reached an answering machine (so potentially the final outbound call leg between Manifone and the telecom operator was answered but Manifone dropped that leg and dropped the one from NGMS without reporting an intermediate CONNECTED), so calls with CPA AnsweringMachine.Recording reported before a DISCONNECTED event should not be accounted as a remotely rejected call (with a Q.850 cause 21 = Call Rejected), but rather equivalent to a locally dropped call (with a Q.850 cause 16 = Normal call clearing). This consideration may apply to call rejection statistics for example, ensure you keep your statistics consistent with Manifone AMD.

## CPA results based on Manifone AMD results
  | CPA Result | AMD Result        | Description
  | :--------- | :---------------- | :----------
  | `"LiveVoice"` | Human          | The CPA Result is notified after the CONNECTED event.
  | `"AnsweringMachine.Recording"` | Answering Machine | The CPA Result is notified before the DISCONNECTED event (and no CONNECTED event is reported).
  | `"Unknown"` |                  | If the call is answered and there was no Manifone AMD result, then if "Manifone AMD" was requested (without fallback to NGMS CA), then a CPA Result "Unknown" is notified immediately after the CONNECTED event.

## XManitermRAMD setting
In general.json, the XManitermRAMD setting (boolean, with the default value set to false) indicates if the Manifone AMD result must rely only on the INVITE response code (false) or if it must rely also on the X-MANITERM-RAMD headers (true).

Manifone AMD results is based primarily on the INVITE response code 200 (Human) and 603 (Answering Machine).

The Maniterm SIP Trunk also provides X-MANITERM-RAMD headers with finer results. The absence of those headers enables to detect that the Manifone AMD was not performed (like if a failover to another provider occurred) and to fallback with NGMS CA.

We do recommend to rely also on the X-MANITERM-RAMP headers for unambiguous Call Analysis results and to enable failover between Manifone AMD and NGMS CA. However some deployments may not forward the X-MANITERM-RAMP headers, like if the Maniterm SIP Trunk is configured on a PBX that does not enable to forward custom SIP headers. 

When relying just on the INVITE response code, beware that side effects may be encountered. For example, if for some reasons a PBX does not route the call to the Maniterm SIP Trunk and if the call is rejected by the called user (603 Decline) without leading to a redirection to his mailbox, then the original response code 603 (Decline) will be forwarded to NGMS and an Answering Machine detection will be reported.

## SIP Trunk failover
NGMS fully supports to create Maniterm SIP Trunk with failover addresses to other providers. In this case the types of Call Analysis to perform should be "Manifone AMD / NGMS CA" (Events `"ca ca-x-maniterm"`).

