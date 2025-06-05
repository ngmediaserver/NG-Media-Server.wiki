# TAPI

This document provides information about the NG Media Server support for the Telephony Application Programming Interface (TAPI).


## Summary

TAPI is a Microsoft API which provides Computer Telephony Integration (CTI) on Windows platforms.

Up to version 5, NG Media Server was designed as a fully featured first-party TAPI Service Provider (TSP). It was running in the context of the Microsoft TAPI service.

Starting with version 6, NG Media Server made a major leap forward and became a standalone service, based on:
- builtin VoIP support.
- builtin Unified Communications Server (UCS) API support.
- dual Windows and Linux support.
- free from Microsoft changing plans, including from the risk to have TAPI or the WAVE API removed from new OS. 
TAPI support was scheduled, but the success of the new highly scalable architecture and RESTful API modified the priorities.

We are evaluating adding again TAPI support in NG Media Server 8.

Current plans and status:

  | Feature        | Support
  | :------------- | :------------
  | CSP-CAPI 	 		| ❌ unsupported (deprecated). Support for ISDN devices with CAPI drivers is no more provided.
  | CSP-VOIP       		| ✅ supported. Support for VoIP (SIP, WebRTC) is a core part (but VoIP is now builtin, there is no more a separate VoIP DLL)
  | TAPI Line      		| ✅ supported. Now, only 2 models are now available:<br>- 1 line capable of N calls ("NG Media Server")<br>- N lines capable of 1 call ("NG Media Server Channel X") : this model a poll of basic lines
  | TAPI Addresses 		| ✅ supported. Now, only 1 address available (the default one) ; there ie no more multiple addresses support,<br>in particular as there is no more CAPI-Controller concept (different ISDN BRI or PRI interfaces: only VOIP)
  | TAPI Calls     		| ✅ supported.
  | TAPI Terminals 		| ❌ unsupported (deprecated). Instead use WebRTC: conference a SIP call with a WebRTC call, and terminate the audio locally or remotely)
  | TAPI Phones    		| ❌ unsupported (deprecated). Instead use WebRTC: conference a SIP call with a WebRTC call, and terminate the audio locally or remotely)
  | TAPI DevConfig 		| ✅ supported??? (1), but deprecating (and may become deprecated), instead use the REST API
  | TAPI Dialogs   		| ✅ supported. Now instead of having a modal dialog, instead opens the Web based Administration UI in the web browser
  | TAPI Provider Caps        	| ✅ supported. Similar (VOIP support only)
  | TAPI Line Caps            	| ✅ supported. Similar (VOIP support only)
  | TAPI Address Caps         	| ✅ supported. Similar (VOIP support only)
  | TAPI Call Status            | ✅ supported. Similar (VOIP support only)
  | TAPI DevSpecific		| ✅ supported (1). Similar (VOIP support only)
  | - TAPI lineGetID           	| ✅ supported (1). Similar (VOIP support only) ; warning some synchronous functions may not be available anymore
  | - TAPI lineDevSpecific     	| ✅ supported (1). Similar (VOIP support only)
  | - TAPI lineSendUserUserInfo	| ✅ supported (1). Similar (VOIP support only)
  | WAVE Driver        	        | ✅ supported (deprecating). We encourage to move on our new builtin extended Play and Record functions.
  | FAX  Support       		| ❌ unsupported
  | - Direct Fax       		| ❌ unsupported, but Planned back (or through other simple extension)
  | - FSP       		| ❌ unsupported (may be deprecated)
  | NGMS SDK            	| ✅ supported (1). Note that comisdn_sdk.dll is now ngmedia_sdk.dll (since v5)
  | Other                       |
  | - NGMS Version        	| ✅ ALPHA/BETA: CAPI and TAPI support will officially will be back in version 8 (current ALPHA/BETA in version 7.4)
  | - TAPI ServiceProvider	| ✅ Names are "NG Media", "NG Media Server", "NGMS", ... (since v5)

Configuration in Registry   : ? may be deprecated and replaced with json file. At least will be placed in HKEY_LOCAL_MACHINE\SOFTWARE\NG Media\NG Media Server instead of HKEY_LOCAL_MACHINE\SOFTWARE\ComISDN\TSP

(1) : note that current (meaning before the v8) TAPI DevSpecific typically rely on binary buffers, but this MAY (2) be switched to JSON (text) in order to provide additional scalability (or an auto detection of JSON or old binary to keep beackward compatibility)

Also, we may enable to create a WebSocket to NG Media Server, enabling a TAPI client to view its calls using the UCS API (let's call this an "hybrid TAPI/UCS" mode),
this way the TAPI client can use:
- TAPI for all legacy TAPI stuff (Call Control, Media Control such as DTMF and Tones),
- WAVE for all legacy Speech Services (Media Stream access)
- New builtin services from the UCS API which are not accessible (or accessible with limited access) from TAPI
  - In particular TAPI is based on a poor model for reporting detailed events to applications (except with 3 x 32 bits dwParams)
  - Whereas the UCS API enables to have notifications as rich as requests.

(2) Even switching to JSON would suffer from many limits of TAPI, like;
- in TAPI, the only call control function that can have parameters extended is lineMakeCall (LINECALLPARAMS.DevSpecific) ; all other call control tipically can't (lineAnswer, lineDrop, ...)
- in TAPI, additional function can be added with the DevSpecific, but this has other limits
So we may not invest in trying to map new functionalities in TAPI
- instead software editors are encouraged to start using the UCS API for using extended functions, like for Speech services (Synthesis, Recognition, Recording, Playback, ...)




-------------------

With version 6, we had to face high needs for Docker containerization support, encrypted call recording, multi channel call recording, speech synthesis, speech recognition, speaker verification, real time configuration and monitoring, ...
New features are extremely 


