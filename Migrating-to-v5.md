## Significant Changes

- Updated to Firebase SDK v9 
- Updated to 3.19 `@jaspero/fb-page-builder`, this is the version where each block in the page builder is now an angular element.

## Migration Guide

- Firebase SDK v9 implements a completely different interface from v8. However, given that we wrap firebase in our own integration and provide `FirebaseDbService` as the `DbService` no changes are needed in any code implementing this service.
- If you used `AngularFire` modules in your code directly those will need to be refactored. You can referee to guides here, for instructions on how to do so:
  - [AngularFire v7](https://github.com/angular/angularfire/blob/master/docs/version-7-upgrade.md)
  - [Firebase v8 -> v9](https://firebase.google.com/docs/web/modular-upgrade) 