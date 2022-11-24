## Significant Changes

- This version completely removes `FileManagerModule` and replaces it with `StorageModule`

## Migration Guide

When using any file field `image`, `file` or `gallery` any references to the file manager should be replaced. Example below:

```json
{
  photo: {
      label: 'PROFILE_IMAGE',
      component: {
        type: 'image',
        configuration: {
          filePrefix: '/users',
          maxSize: 10485760,
          uploadMethods: [{
            id: 'storage',
            label: 'Storage',
            component: JSX(<jms-e-storage-select />),
            configuration: {
              route: '/users',
              hidePath: false,
              filters: [{
                value: (file) => file.contentType.startsWith('image/')
              }],
              allowUpload: false
            }
          }]
        }
      }
    }
}
```