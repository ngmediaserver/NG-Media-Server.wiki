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





-------------------

: we had to face high needs for Docker containerization support, encrypted call recording, multi channel call recording, speech synthesis, speech recognition, speaker verification, real time configuration and monitoring, ...
New features are extremely 


