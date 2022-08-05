## Setting up Firestore Backups

1. Add a schedule function
```ts
import * as admin from 'firebase-admin';
import * as functions from 'firebase-functions';
import {STATIC_CONFIG} from '../consts/static-config.const';

export const backup = functions
  .region(STATIC_CONFIG.region)
  .pubsub.schedule('0 23 * * *')
  .onRun(async () => {

    const client = new admin.firestore.v1.FirestoreAdminClient();
    const projectId = process.env.GCP_PROJECT || process.env.GCLOUD_PROJECT;
    const databaseName = client.databasePath(projectId as string, '(default)');

    return client.exportDocuments({
      name: databaseName,
      outputUriPrefix: 'gs://' + projectId + '-backup',
      collectionIds: []
    })
      .then((responses: any) => {
        const response = responses[0];
        console.log(`Operation Name: ${response['name']}`);
      })
      .catch((err: any) => {
        console.error(err);
        throw new Error('Export operation failed');
      });
  });
```
2. Give your cloud functions service account `yourproject@appspot.gserviceaccount.com` the "Cloud Datastore Import Export Admin" role. You can do this in the [GCE console](https://console.cloud.google.com/home/dashboard) or by running this script:
```bash
gcloud projects add-iam-policy-binding yourproject \
  --member serviceAccount:yourproject@appspot.gserviceaccount.com \
  --role roles/datastore.importExportAdmin
```
3. Create a new storage bucket, you can do so [here](https://console.cloud.google.com/storage/browser). Make sure to call the bucket `[projectId]-backup` and set it in the same region as the bucket you need to backup.  

## Custom Services for Modules

It's often useful to be able to use a different service for a particular module. By default for generating an overview view JMS uses [`DefaultOverviewService`](https://github.com/Jaspero/jms/blob/main/client/projects/cms/src/app/modules/dashboard/modules/module-instance/services/default-overview.service.ts) and for the single view it uses [`DefaultSingleService`](https://github.com/Jaspero/jms/blob/main/client/projects/cms/src/app/modules/dashboard/modules/module-instance/services/default-single.service.ts). 
You can follow the steps below in order to use a different service for either:
1. Create a new service that implements either [`OverviewService`](https://github.com/Jaspero/jms/blob/main/client/projects/cms/src/app/modules/dashboard/modules/module-instance/interfaces/overview-service.interface.ts) or [`SingleService`](https://github.com/Jaspero/jms/blob/main/client/projects/cms/src/app/modules/dashboard/modules/module-instance/interfaces/single-service.interface.ts). 
2. Provide the service in [`ModuleInstanceModule`](https://github.com/Jaspero/jms/blob/main/client/projects/cms/src/app/modules/dashboard/modules/module-instance/module-instance.module.ts) like so:
```ts
{
  provide: 'exampleOverviewService',
  useClass: ExampleOverviewService
}
```
3. In your module define it under either `module.layout.overview.service` or `module.layout.instance.service`.

## Firebase Storage CORS Configuration

This isn't something that is needed by default for JMS, however if you ever need to make requests to firebase storage from a browser environment it is necessary to configure CORS.

Add cors configuration for your storage bucket. The below is an example of how this looks for https://fireshop.jaspero.co/.

```json
[
  {
    "origin": ["https://fireshop.jaspero.co/", "https://fireshop.admin.jaspero.co/"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

Create a cors.json file with the above configuration and run the below command, replacing jaspero-site with the name of the bucket you'll be using.

```bash
gsutil cors set cors.json gs://jaspero-site.appspot.com
```