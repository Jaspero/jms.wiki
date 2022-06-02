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
3. Create a new storage bucket, you can do so [here](https://console.cloud.google.com/storage/browser). Make sure to call the bucket `[projectId]-bucket` and set it in the same region as the bucket you need to backup.  