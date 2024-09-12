# Manifone AMD
Manifone provides Answering Machine Detection (AMD) services, in particular it is capable to detect - based on the signaling provided by some mobile phone operators - that the call reached the voice mailbox of the called party.

NGMS 7.4+ supports Manifone AMD.

## Setting up a SIP Trunk with Manifone
Contact Manifone to get a Maniterm SIP Trunk.
No specific configuration is required on the NGMS side, just follow the Maniterm SIP Trunks prerequisites.

## indicating if Manifone must use AMD
When calling on a Maniterm SIP Trunk, you can indicate on a per call basis if Maniphone AMD must be used.
* **Default**: indicate that the Maniterm campaign default settings apply (on maniterm.com, in the campaign settings, configure the AMD option). In the MAKECALL request, nothing particular is required.
* **Enabled**: indicate to Manifone that AMD must be enabled on the call. In the MAKECALL request, add the following parameter: `AdditionalHeader: "X-MANITERM-AMD: 1"`
* **Disabled**: indicate to Manifone that AMD must be disabled on the call. In the MAKECALL request, add the following parameter: `AdditionalHeader: "X-MANITERM-AMD: 0"`

## indicating if Manifone AMD results must be used

NGMS 7.4+ enables to send and report progress messages (SIP 183 Session Progress).

