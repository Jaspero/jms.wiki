## Firebase Requirements

- Firestore
- Storage (you could get away without setting this up in case you don't need file storage)

## Setup Script 

The setup script located in `setup/setup.js` is intended to hasten the installation of
a new Firebase project using `jms` [_as well as allowing for easier migrations to other projects if all of the modules are set up through it_](https://github.com/Jaspero/jms/wiki/Initial-Setup/_edit#defining-modules-in-setup-script). It sets up all the prerequisites required to lift the client application and log in. 

Before starting make sure you have a Firebase project created along with at least one application.

1. Create a service account through the firebase dashboard (you can find it under project settings > service accounts)
2. Add the service account to `setup/serviceAccountKey.json`
3. Run `npm ci` in `setup/`
4. Update the initial list of users and roles. Make sure to add your email to the list. 
5. Either enable google or facebook as a third party auth provider or email/password in the firebase dashboard under Authentication. If you're going to authenticate with email/password create
an account with your email before logging in. 
6. Run `node setup.js` to update Firestore.

## Defining Modules in Setup Script

Instead of using the modules editor in JMS you can define your modules through `setup.js`. They will be persisted to Firestore when ever you run `node setup.js`. 

__note:__ Keep in mind that the entire document for a module is replaced in this way. Meaning if you edited the module subsequently through JMS those changes would be lost.