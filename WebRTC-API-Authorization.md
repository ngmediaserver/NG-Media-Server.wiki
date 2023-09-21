This document provides information on how to compute an authorization token for the RTC API.

With WebRTC calls, NG Media Server requests a valid authorization parameter in order to allow outgoing calls and registrations for incoming calls.

The authorization parameter is a signature of the parameters used in the outgoing call or registration request. The signature is based on the user credentials and it has a time limited validity.

Softwares based on the RTC API must compute the authorization token. With Version 7, the computation can be performed either on the client side (Web Browser) or the server side (Application Server). With Version 6, it had to be performed on the server side.

## Sample Code

Sample code is available in project [WebRTC-API-Authorization](../WebRTC-API-Authorization).

## Test

NG Media Server can compute a test authorization token.

This feature is designed to help developers validate that their implementation of the authorization token computation is valid. It is available only in "developer mode". To enable the "developer mode", in product.json, add the field "DeveloperMode": true and restart NG Media Server.

In production, the "developer mode" must be disabled; the authorization token must be computed by the software using the RTC API.

`POST /rtc_authorization`

Input parameters:

  | Parameter | Type | Description
  | --------- | ---- | --------------
  | to       | string | parameter of makeCall or registerCall
  | toName   | string | parameter of makeCall (optional)
  | from     | string | parameter of makeCall
  | fromName | string | parameter of makeCall (optional)
  | domain   | string | parameter of makeCall or registerCall (optional)
  | subject  | string | parameter of makeCall (optional)
  | uui      | string | parameter of makeCall (optional)
  | credentialUsername  | string | User computing the authorization - Username
  | credentialPassword  | string | User computing the authorization - Password
  | credentialTimestamp | number | Time when requiring the generation of the Authorization token (optional), expressed as the number of seconds elapsed since 00:00:00 UTC, January 1, 1970 (Unix timestamp). When not provisioned by the client, the current server time is used.
  | credentialDelay     | number | Validity delay of the Authorization token (optional), expressed in seconds. When not provisioned by the client, zero is used.

Output parameters:
  | Parameter | Type | Description
  | --------- | ---- | -----------
  | authorization | string | the computed authorization token

Authorization token validity period:
- At least a credentialTimestamp or a credentialDelay is required.
- Both parameters are used to compute the authorization token expiry: `Expiry = credentialTimestamp + credentialDelay`
- The credentialDelay should typically not be more than 15 seconds.

## Sample Code

Here is a sample Node.js code computing the authorization parameter:

```javascript
// Sample Code - node.js
const crypto = require('crypto');
const hapi   = require('hapi'  );

// The following settings must match those of your NG Media Server
const ngmsUsername = 'your-ngms-administrator-username';
const ngmsPassword = 'your-ngms-administrator-password';

// This sample is listening on port 3000
const server = new hapi.Server({
  port: 3000,
});

async function main() {
  // Start the server
  await server.start();

  // This function generates the authorization token
  async function hmacSha1(data, password) {
    return new Promise((resolve, reject) => {
      const hmac = crypto.createHmac('sha1', password);

      hmac.on('readable', () => {
        let hash = hmac.read();
        if (hash) {
          resolve(hash.toString('base64'));
          return;
        }else{
          return 'hmac error';
        }
      });

      hmac.write(data);
      hmac.end();
    });
  }

  // With this sample, the client page must performs a GET on /api/computeAuthorization in order to get the authorization parameter
  // input (query string):
  // - to: the requested called URI (/number)
  // output (JSON):
  // - authorization: the authorization parameter to pass in MakeCall or Register.
  // - from (optional): the from parameter that was used (if any) ; see below
  server.route({
    method: 'GET',
    path: '/api/computeAuthorization',
    handler: async (request, reply) => {
		
      // *** Here your code MUST verify that the client page requesting the authorization token is allowed. ***
      // *** Typically you MAY check that the requests is associated with an active user session. ***
      // *** An authorization parameter MUST be delivered only if all input parameters are allowed. ***
      // The authorization parameter signs the input parameters

      let paramTo       = request.query.to      ;
//    let paramFrom     = request.query.from    ;
      let paramFrom     = undefined; // Here, the from parameter is typically left empty or it is set here to reflect the user logged in this session
      let paramFromName = request.query.fromName;
      if (paramTo !== undefined) {
        let data = '\n\n' + paramTo + '\n\n' + ((paramFrom === undefined) ? "" : paramFrom) + '\n\n\n\n'; // Warning: in JS an undefined value should be explicitly replaced by "" else it will be replaced by "undefined"
        const validityPeriod = 10;  // In seconds
        let expiry = (Math.floor(new Date() / 1000) + validityPeriod); // Number of seconds since January 1, 1970
        let tmpUsername = expiry + ':' + ngmsUsername;

        const authorization = await hmacSha1(data + tmpUsername, ngmsPassword) + ':' + tmpUsername;
        return { authorization: authorization, from: paramFrom, }
      }else{			
        const err = { cause: 1, display: "Unallocated (unassigned) number", type: "release", };
        return err;			
      }
    },
  });
}

main();
```
