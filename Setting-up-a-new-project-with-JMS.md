A great way to start a new project from a branch of jms is to use [@jaspero/quick-remote](https://github.com/Jaspero/quick-remote).

```
npx @jaspero/quick-remote r Jaspero/jms -p [your-project]
```

If you don't have [npx](https://www.npmjs.com/package/npx) installed globally you can run `npm i -g npx`.

This will clone your project, create a remote origin called "jms" and merge in jms/master.
You can also use it to start from flavor branches by adding `-m [some-branch]`. To start from a workspace configured for multiple projects in angular you can run: 

```
npx @jaspero/quick-remote r Jaspero/jms -b flavor/mw -p [your-project]
```