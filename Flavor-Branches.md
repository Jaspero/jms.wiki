Flavor branches are branches with various adjustments to the core project, for instance, this could be a branch with various [@jaspero/form-builder](https://github.com/Jaspero/schema-forms) library integrations. They are kept up to date with the master branch and are intended to provide faster starting points for specific projects.

## Multi-project [flavor/mw](https://github.com/Jaspero/jms/tree/flavor/mw)

This branch has an adjusted client project structure that (unlike the core project) has Angular configured for multiple projects.

**Note:** This is now the `main` branch. We couldn't find a good reason why not to always prefer the multiple project setup even if it's ultimately a single project in the repo.

## Blog [flavor/mw-blog](https://github.com/Jaspero/jms/tree/flavor/mw/blog)

This branch features a complete blog example on top of the mw branch. It includes a number of [Jaspero/schema-forms](https://github.com/Jaspero/schema-forms) plugins:

- [WYSIWYG](https://github.com/Jaspero/schema-forms#tinymce-wysiwyg-editor)
- [Page Builder](https://github.com/Jaspero/schema-forms#page-builder)
- [Form UI](https://github.com/Jaspero/schema-forms#form-ui)
- [Code Editor](https://github.com/Jaspero/schema-forms#monaco-editor)