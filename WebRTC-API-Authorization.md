This document provides information on how to compute an authorization token for the RTC API.

With WebRTC calls, NG Media Server requests a valid authorization parameter in order to allow outgoing calls and registrations for incoming calls.

The authorization parameter is a signature of the parameters used in the outgoing call or registration request. The signature is based on the user credentials and it has a time limited validity.

Softwares based on the RTC API must compute the authorization token. With Version 7, the computation can be performed either on the client side (Web Browser) or the server side (Application Server). With Version 6, it had to be performed on the server side.

## Sample Code

Sample source code is available in project [WebRTC-API-Authorization](../WebRTC-API-Authorization).

## Test

The REST API enables to compute a test authorization token.

This feature is designed only to help developers validate that their implementation of the authorization token computation is valid. It is available only in developer mode. To enable the developer mode, in product.json, add the field `"DeveloperMode": true` and restart the NG Media Server service.

In production, the developer mode must be disabled; the authorization token must be computed by the software using the RTC API.

**Reference:**

`POST /rtc_authorization`

Input parameters:

  | Parameter | Type | Description
  | --------- | ---- | --------------
  | to       | string            | parameter of makeCall or registerCall
  | toName   | string (optional) | parameter of makeCall
  | from     | string            | parameter of makeCall
  | fromName | string (optional) | parameter of makeCall
  | domain   | string (optional) | parameter of makeCall or registerCall
  | subject  | string (optional) | parameter of makeCall
  | uui      | string (optional) | parameter of makeCall
  | credentialUsername  | string | User computing the authorization - Username
  | credentialPassword  | string | User computing the authorization - Password
  | credentialTimestamp | number (optional) | Time when requiring the generation of the Authorization token, expressed as the number of seconds elapsed since 00:00:00 UTC, January 1, 1970 (Unix timestamp). When not provisioned by the client, the current server time is used.
  | credentialDelay     | number            | Validity delay of the Authorization token (optional), expressed in seconds. When not provisioned by the client, zero is used.

Output parameters:
  | Parameter | Type | Description
  | --------- | ---- | -----------
  | authorization | string | the computed authorization token

Authorization token validity period:
- At least a credentialTimestamp or a credentialDelay is required.
- Both parameters are used to compute the authorization token expiry: `Expiry = credentialTimestamp + credentialDelay`
- The credentialDelay should typically not be more than 15 seconds.
