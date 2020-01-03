## Firebase Requirements

- Firestore
- Storage (you could get away with out setting this up in case you don't need file storage)

## Setup Script 

1. Create a service account through the firebase dashboard
2. Add the service account to `setup/serviceAccountKey.json`
3. Run `npm ci` in `setup/`
4. Update the initial list of users and roles. Make sure to add your email to the list. 
5. Either enable google or facebook as a third party auth provider or email/password in the 
firebase dashboard under Authentication. If you're going to authenticate with email/password create
an account with your email before logging in. 