## Significant Changes
- No longer storing modules in database, they are now just constants in source.
- Defining module authorization rules directly in `firestore.rules`.
- Using [Firebase emulators](https://firebase.google.com/docs/emulator-suite/) by default in development.
## Migration Guide
- If your modules aren't already in source in `setup` they need to be migrated there. 
- `setup/collections/settings.collection.ts` is no longer a thing and the navigation (`layout.navigation`) has moved to `client/src/environments/static-config.ts`.
## Side Notes
- Navigation is no longer generated from modules by default so a navigation object in `static-config.ts` is required.