This sample web page shows 

NG Media Server requests an authorization parameter in order to allow outgoing calls.

This authorization parameter must be computed on your server.

Here is a sample node.js code computing the authorization parameter:

`
This is my sample code

Going from one line to another line
`

Hello

`
// Sample Code
const crypto = require('crypto');
const Hapi = require('hapi');

// NGMS Infos
const adminUsername = 'AdministratorUsernameNGMediaServerUI';
const adminPassword = 'AdministratorPasswordNGMediaServerUI';
const ngmsHost = 'AdresseIpNgms';

// Notre serveur nodejs C)coute sur le port 3000
const server = new Hapi.Server({
  port: 3000,
});

async function main() {
	// Démarrage du serveur NodeJS
	await server.start();

	// Fonction à appeler qui génère le token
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
		path: '/api/user/authcallagent',  // URL que le client devra contacter pour demander son Token, en passant un "to:'numC)roAappeler'" en paramC(tre
		handler: async (request, reply) => {
		
			// Ici en gros on vC)rifie qu'une session est active (que l'utilisation qui fait la requC*te est donc
			// au prC)alable authentifiC), si c'est le cas, on va automatiquement rC)cupC)rer son username dans le from
			// afin de passer C)galement ce paramC(tres dans la fonction qui va gC)nC)rer notre token
			var time = new Date().getTime();
			var utcDateNow = new Date(time);
			if (request.query.to !== undefined) {
				let data = '\n\n' + request.query.to + '\n\n' + request.query.from + '\n\n\n\n';
				let expiry = Math.floor(new Date() / 1000) + 10000;
				let tmpUsername = expiry + ':' + adminUsername;

				const token = await hmacSha1(adminPassword, data + tmpUsername) + ':' + tmpUsername;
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
`
