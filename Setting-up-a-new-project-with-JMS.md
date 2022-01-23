## Set Up With [@jaspero/cli](https://github.com/Jaspero/cli)

Our CLI is intended to provide the quickest way to set up a new project from JMS.

First install it by running: 

```
npm i -g @jaspero/cli
```

Now you can use it to set up a new/existing firebase project and github repo for JMS.

```
jaspero jms init
```

Follow the on screen instructions as they guide you through the set up.

## Set Up With [@jaspero/quick-remote](https://github.com/Jaspero/quick-remote)

A great way to start a new project from a branch of jms is to use [@jaspero/quick-remote](https://github.com/Jaspero/quick-remote).

```
npx @jaspero/quick-remote r Jaspero/jms -p [your-project]
```

__note:__ If you don't have [npx](https://www.npmjs.com/package/npx) installed globally you can run `npm i -g npx`.

This will clone your project, create a remote origin called "jms" and merge in jms/master.
You can also use it to start from flavor branches by adding `-m [some-branch]`. To start from a workspace configured for multiple projects in angular you can run: 

```
npx @jaspero/quick-remote r Jaspero/jms -b flavor/mw -p [your-project]
```

## Firebase Project Requirements

- Firestore
- Storage (you could get away without setting this up in case you don't need file storage)
- In order to user MFA you'll need to enable SMS verification for your GCE project [here](https://console.cloud.google.com/customer-identity/mfa?authuser=1&_ga=2.3796469.490524672.1605569660-1421419803.1575324252&_gac=1.27825230.1605277660.Cj0KCQiA-rj9BRCAARIsANB_4ACnZJzvNPaymGZ_qRYpnzAuU8u5I0QrVXA_K4jdi4eQSzkHW3OZOhsaAmA3EALw_wcB).

### Action Controller

We have a special rest function `actionController`. This is the only one that isn't deployed as part of the `cms` grouping. We use it as a "Action URL" for all of the email actions. This gives us some control over the destination where users are taken in actions like password reset. 
To set this up you will need to go to your firebase console, navigate to templates and change the "Action URL" to https://[cms-url]/actionController.

In addition we also rewrite `/handler` to `actionController` in `firebase.json`. This gives us a nice clear url for all of the email actions.

### Storage rules

Depending on your project you might need to adjust `storage.rules` by default they make root and generated folder files publicly available for reading and open to admins for writing. You can find instructions for updating them [here](https://firebase.google.com/docs/storage/security/get-started).

### Enabling Email Templates

In order to support different urls for different actions (such as reset-password, mfa, verify-email... [read more here](https://console.firebase.google.com/u/1/project/jaspero-jms/authentication/emails)) we use a rest cloud function [source](https://github.com/Jaspero/jms/blob/master/functions/src/rest/action-controller.ts). The url of this funciton needs to be set as the action URL 
in your firebase project.

The function reads the continue url and forward the request along with all query params to it.
Emails are sent through sendgrid so a sendgrid account will be required and a api key needs to be added to `prod.sendgrid.key` and `dev.sendgrid.key` in functions. 
Additionally a `prod.esecret` and `dev.esecret` needs to be added. This is for generating custom tokens to get around the 1 day expiration date on firebase custom tokens.

### Enabling Impersonation

JMS includes an impersonation function which lets admins impersonate (log in as) any other user of the platform. Before it can be used on a new project you will need to enable IAM Service Account Credentials in your google cloud console. You can do that by visiting the link https://console.developers.google.com/apis/api/iamcredentials.googleapis.com/overview?project=[PROJECT_ID].

You will also need to add the `iam.serviceAccounts.signBlob` permission to your default service account (the one the Cloud Functions uses). By default this service account will have the role "App Engine default service account" and you'll want to additionally give it the "Service Account Token Creator" role (it includes the `iam.serviceAccounts.signBlob` permission).

## Setup Script 

The setup script located in `setup/setup.js` is intended to hasten the installation of
a new Firebase project using `jms` [_as well as allowing for easier migrations to other projects if all of the modules are set up through it_](https://github.com/Jaspero/jms/wiki/Initial-Setup/_edit#defining-modules-in-setup-script). It sets up all the prerequisites required to lift the client application and log in. 

Before starting make sure you have a Firebase project created along with at least one application.

1. Create a service account through the firebase dashboard (you can find it under project settings > service accounts)
2. Add the service account to `setup/serviceAccountKey.json`
3. Run `npm ci` in `setup/`
4. Update the initial list of users and roles. Make sure to add your email to the list. 
5. Either enable google or facebook as a third party auth provider or email/password in the firebase dashboard under Authentication. If you're going to authenticate with email/password create an account with your email before logging in. 
6. Run `node setup.js` to update Firestore.