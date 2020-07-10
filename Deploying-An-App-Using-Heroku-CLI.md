Heroku is a cloud platform as a service (PaaS) supporting several programming languages. Heroku was one of the first cloud platforms and has been in development since June 2007. In the beginning it only supported the programming language `Ruby`, but nowadays they also support: `Node.js`, `Java`, `PHP`, `Python`, `Go`, `Scala` and `Clojure`. For this reason Heroku is said to be a **polyglot** platform as it has features for developers to build, run and scale apps in a similar manner across most languages.

> polyglot is a computer program or script written in a valid form of multiple programming languages, which performs the same operations or output independent of the programming language used to compile or interpret it.

In this article we will discuss how you can use Heroku to deploy your app using Heroku CLI.

## Table of Contents

* [Deploying To Heroku](#Deploying-To-Heroku)
  * [Create A New Domain](#Create-A-New-Domain)
  * [Clone Git Repository](#Clone-Git-Repository)
  * [Add Environment Variables To Config Vars](#Add-Environment-Variables-To-Config-Vars)
  * [Test Your App](#Test-Your-App)
  * [Errors](#Errors)
* [Rename Heroku App](#Rename-Heroku-App)
  * [Update Git Remotes](#Update-Git-Remotes)
* [Conclusion](#Conclusion)
* [Sources](#Sources)

## Deploying To Heroku

When you finished your app you probably would like to deploy your app so that users can actually start using it.

To deploy your app with Heroku you first need to create an account using this [link](https://signup.heroku.com/).

After you created your account you need to login. To do this open you terminal, go to your project, make sure your in the `master branch` of your repository and login to Heroku CLI by running the `login` command:
```
    heroku login
```

### Create A New Domain

Now, to deploy your app, you need to create a new domain on Heroku. You can do this by running the `create` command:
```
    heroku create
```
Heroku will generate a random domain name for your app, you can change this later.
If you now go to [your Heroku dashboard](https://dashboard.heroku.com/apps), you will see your app listed on your dashboard.

### Clone Git Repository

Now, the next step would be to clone the Git repository. You can do this by running the `git:remote` command:
```
    heroku git:remote -a name-of-the-app
```
Make sure that you replace `name-of-the-app` with the (by Heroku generated) name of your app.

Once you have cloned the repository, you can push your `master branch` to Heroku. For this you can run the following commands:
```
    git add .
    git commit -m "Heroku"
    git push heroku master
```
This could take a while, depending on how big your Git repository is.

### Add Environment Variables To Config Vars

**Are you using a `.env file` in your app?** Then you need to add your environment variables you defined in your `.env file` to your Heroku `config vars` before continuing. You can do this by running the `config:set` command:
```
    heroku config:set YOUR_ENV_VARIABLE=value
```

To view all the current config var values of your app, you can run the `config` command:
```
    heroku config
```

And if you want to view a specific config var value you can use the `config:get` command:
```
    heroku config:get YOUR_ENV_VARIABLE
```

And finally, if you want to remove a config var, you can use the `config:unset` command:
```
    heroku config:unset YOUR_ENV_VARIABLE
```

### Test Your App
When you are finished with all the above steps can finally open the app in your browser to check if everything is working. To open the app you can simply use:
```
    heroku open
```

### Errors

When you run into an error, you can use the following command to see the logs.
```
    heroku logs --tail
```

A common error with Heroku is that a module that is included in your `package.json` is missing from the build or the production app, because it has been removed by Heroku during pruning (which means that Heroku will look at which modules are no longer required by the app and will remove those modules). The error would look something like this:
```
    internal/modules/cjs/loader.js:960
      throw err;
      ^

    Error: Cannot find module 'express'
```
In order to create a smaller slug size for apps, the buildpack will prune out the `devDependencies` from your `package.json` at the end of the build, so that the slug will only include the `dependencies` that are listed at runtime. If there is a dependency that is in the `devDependencies` that is needed after the prune occurs, the first solution is to move the dependency to `dependencies` in your `package.json`, so it is not removed. After you did this you need to push your changes to your `master branch` and then push your `master branch` to Heroku.

The second solution would be to turn off pruning of `devDependencies` altogether. To do this, you need to set the config var `NPM_CONFIG_PRODUCTION` to `false`. You can do this by running the `config:set` command as follows:
```
    heroku config:set NPM_CONFIG_PRODUCTION=false
```

And if your app is using `Yarn`, instead of `NPM`, you need to set the config var `YARN_PRODUCTION` to `false` instead of `NPM_CONFIG_PRODUCTION`. You can do this by running the `config:set` command as follows:
```
    heroku config:set YARN_PRODUCTION=false
```

## Rename Heroku App

You can rename your app at any time by running the command below:
```
    heroku apps:rename new-name
```
When you rename an app, it immediately becomes available at the new corresponding `herokuapp.com` subdomain (`new-name.herokuapp.com`) and unavailable at the old one (`old-name.herokuapp.com`).

### Update Git Remotes

If you use the Heroku CLI to rename your app from inside its associated Git repository, your local Heroku remote is updated automatically. **However, other instances of the repository must update the remote’s details manually.**

You can run the following commands to update the remote’s details in other repository instances:
```
    git remote rm heroku
    heroku git:remote -a new-name
```
Replace `new-name` with the new name of the app, as specified in the `rename` command.

## Conclusion

Now, wasn't that easy! I hope this article gave you the tools to start using the Heroku CLI yourself and will help you to deploy your website. And if this was the first time you worked with the terminal to deploy a website: awesome! I hope this made you wanting to use it more in the future. And keep in mind, don't be scared to do something wrong! If you follow all the steps and read all the outputs of your terminal, you'll be fine!

## Sources

- [Heroku](https://en.wikipedia.org/wiki/Heroku)
- [Polyglot](https://en.wikipedia.org/wiki/Polyglot_(computing)/)
- [Heroku - Config Vars](https://devcenter.heroku.com/articles/config-vars)
- [Heroku - Troubleshooting Node Deploys](https://devcenter.heroku.com/articles/troubleshooting-node-deploys)
- [Heroku - Renaming Apps](https://devcenter.heroku.com/articles/renaming-apps)