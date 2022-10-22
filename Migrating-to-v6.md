## Significant Changes

- This version includes the update of [@jaspero/form-builder](https://github.com/Jaspero/schema-forms) to version 5.4.0 which refactors how operations that need to happen on form builder save are performed. JMS makes heavy use of this feature.
- The `authorization` property on modules has been depreciated and removed. Permissions are now controlled by a `permissions` object that lives on the `roles` collection. Permissions for each user are updated when ever a role is updated.

## Migration Guide

- We consider this release to be a breaking release because even though by default no fields are added to the form builder in JMS core this feature is still encouraged and used in almost all (apart from the most basic) JMS implementations. 
- Every custom field you created that makes use of the `save` method will need to be refactored to align with the new format in [@jaspero/form-builder](https://github.com/Jaspero/schema-forms). 
- Instead of having a `save` method those fields should now use the `window.jpFb.assignOperation` method to define a `save` method that will be used when the form builder triggers its `save` method. This commit contains a few good examples of this refactor https://github.com/Jaspero/schema-forms/commit/af89035fea64143864d7098896a5130118017acc
- You will need to update each role according to your requirements with the new permissions.