## Firebase Requirements

- Firestore
- Storage (you could get away without setting this up in case you don't need file storage)

## Setup Script 

The setup script located in `setup/setup.js` is intended to hasten the installation of
a new Firebase project using `jms`. It sets up all the prerequisites required to lift the client application and log in. 

Before starting make sure you have a Firebase project created along with at least one application.

1. Create a service account through the firebase dashboard
2. Add the service account to `setup/serviceAccountKey.json` (you can find it under project settings > service accounts)
3. Run `npm ci` in `setup/`
4. Update the initial list of users and roles. Make sure to add your email to the list. 
5. Either enable google or facebook as a third party auth provider or email/password in the firebase dashboard under Authentication. If you're going to authenticate with email/password create
an account with your email before logging in. 
6. Run `node setup.js` to update Firestore.