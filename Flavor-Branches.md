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

## Static site with Svelte [flavor/static-svelte](https://github.com/Jaspero/jms/tree/flavor/static-svelte)

A blog example using our [Page Builder](https://github.com/Jaspero/schema-forms#page-builder) in combination with [SvelteKit](https://kit.svelte.dev/). The website is completely static and uses [web components](https://www.webcomponents.org/) for dynamic functionality. 

There are a number of caveats you need to be aware of when working with this flavor.
- The page builder compiles each individual block on the front end before being saved to the database. This means that any changes you make to blocks won't be in effect on the website until the blocks are recompiled by going in to a page in the CMS and triggering save.
- Web components are their own project in the branch in the folder `web-components`. When ever changing something there you'll need to run `build:elements` for it to take effect in the website and cms. This script builds the elements and then copies them in to each project.
- When adding new web components you'll need to add the script for it in `client\projects\cms\src\index.html` so that they are loaded for the CMS.
- It's also important to always name the selector (e.g. `jpe-blog`) exactly how you name the file (e.g. `blog.js`) without the `jpe-` prefix. This is because of how the website project parses pages to determine which web components need to imported.

## Static Webshop with Svelte [flavor/static-svelte-shop](https://github.com/Jaspero/jms/tree/flavor/static-svelte-shop)

This is an extension on [flavor/static-svelte](https://github.com/Jaspero/jms/tree/flavor/static-svelte). It's a minimal functional shop. 

- Products, Categories and tags
- Carts, Orders, Invoices
- Stripe integration