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

// This sample Node.js application server is listening on port 3000
const server = new hapi.Server({
  port: 3000,
});

async function main() {
  // Node.js server starting
  await server.start();

  // This function is generating the authorization token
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
		method: 'GET',
		path: '/api/computeAuthorization',  // The client page must call this URL is order to get the authorization parameter
		handler: async (request, reply) => {
		
			// *** here your code should verify that the client page requesting the authorization token is allowed.
Ici en gros on vC)rifie qu'une session est active (que l'utilisation qui fait la requC*te est donc
			// au prC)alable authentifiC), si c'est le cas, on va automatiquement rC)cupC)rer son username dans le from
			// afin de passer C)galement ce paramC(tres dans la fonction qui va gC)nC)rer notre token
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
