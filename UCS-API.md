# UCS API

This document provides information about the NG Media Server UCS (Unified Communications Server) API.


## Summary
The UCS API enables client applications to manage calls:
* signaling: create call, answer, redirect, hold, transfer, ... 
* conference
* playlist
* recording
* tone
* digits (DTMF)
* speech recognition and synthesis.

The UCS API is a specific part of the general NG Media Server REST API: it is the "calls" collection of the REST API. 

## Reference documentation
The latest UCS API documentation is available online at: https://ngmediaserver.com/ngmsapi

This document is based on the Open API specifications. It can be viewed and tested with third party tools, like Swagger UI. The API definition file is available at: https://localhost:5081ngmediaserver.com/ngmsapi/api.json; replace localhost:5081 with the host name and port of your NG Media Server.

## Accessing the UCS API

**The UCS API must be accessed with the [[REST over WebSocket]] protocol**.

The corresponding WebSocket URL is: **[wss://localhost:5081/ngms/ucs](wss://localhost:5081/ngms/ucs)**; replace localhost:5081 with the host name and port of your NG Media Server. Authentication username and password must be passed using the HTTP basic authentication mechanism. When the HTTP basic authentication is not available in an environment, a userinfo parameter may be provided in the URL using the format userinfo=username:password

*Note: the UCS API may be accessed with the HTTP protocol for test purposes (like with Swagger UI). However subscriptions - to receive Notifications - are not supported by the UCS API with the HTTP protocol.*

*The UCS API may also be used with the JSON-RPC 2.0 over WebSocket protocol for test purposes (WebSocket TEXT frames are used to transport JSON-RPC 2.0 Requests or Responses objects, JSON-RPC 2.0 methods are based on the Open API operationId). The corresponding WebSocket URL is https://localhost:5081/ngms/ucs-rpc. This support may be dropped in a near future.*

The [[UCS API Upgrade Guide]] explains how to upgrade from the Web Services API to the UCS API.

## UCS API Tester
The [UCS API Tester](https://ngmediaserver.com/ngmediahub#ucsapitester) web page enables to test calls directly from the UCS API. Based on the [[REST over WebSocket]] protocol, it can also be used as a sample client implementation reference.