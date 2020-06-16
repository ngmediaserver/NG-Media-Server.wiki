This document provides sample code to compute an authorization token with the RTC API.

NG Media Server requests an authorization parameter in order to allow outgoing calls and to register to receive incoming calls.

This authorization parameter must be computed on your server.

Here is a sample Node.js code computing the authorization parameter:

```
// Sample Code
const crypto = require('crypto');
const hapi = require('hapi');

// The following settings must match those of your NG Media Server
const ngmsUsername = 'your-ngms-administrator-username';
const ngmsPassword = 'your-ngms-administrator-password';
const ngmsHost = 'your-ngms-host-address';

// This sample is listening on port 3000
const server = new hapi.Server({
  port: 3000,
});

async function main() {
  // Node.js server is starting
  await server.start();

  // This function generates the authorization token
  async function hmacSha1(password, data) {
    return new Promise((resolve, reject) => {
      const hmac = crypto.createHmac('sha1', password);

      hmac.on('readable', () => {
        let hash = hmac.read();
        if (hash) {
          resolve(hash.toString('base64'));
          return;
        } else {
          return 'hmac error';
        }
      });

      hmac.write(data);
      hmac.end();
    });
  }

  server.route({
    // The client page must perform a GET on /api/computeAuthorization in order to get the authorization parameter
    // input:
    // - to: the requested called URI (/number)
    // - from (optional): an optional caller URI (/number)
    // output:
    // - authorization: the authorization parameter to pass in MakeCall or Register.
    // - from (optional): the Caller URI (/number) that should be used. 
    // Here the from information is useful only when the NG Media Server should receive a Caller URI (/number) 
    // and if the web page is not aware of this information (for example, this sample may be modified and a user 
    // that has registered a session with the identifier "johnsmith@localdomain.com" may need to call 
    // NG Media Server indicating a Caller URI (/number) 3005)
    method: 'GET',
    path: '/api/computeAuthorization',
    handler: async (request, reply) => {
		
      // *** here your code MUST verify that the client page requesting the authorization token is allowed. ***
      // *** Typically you MAY check that the requests is associated with an active user session. ***

      var time = new Date().getTime();
      var utcDateNow = new Date(time);
      if (request.query.to !== undefined) {
        let data = '\n\n' + request.query.to + '\n\n' + request.query.from + '\n\n\n\n';
        let expiry = Math.floor(new Date() / 1000) + 10000;
        let tmpUsername = expiry + ':' + ngmsUsername;

        const token = await hmacSha1(ngmsPassword, data + tmpUsername) + ':' + tmpUsername;
        return {
          authorization: token,
          from: request.query.from,
        }
      } else {			
        const err = {
          cause: 1,
          display: "Unallocated (unassigned) number",
          type: "release",
        };
			
        return err;			
      }
    },
  });
}

main();
```
