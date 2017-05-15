
## A couple caveats

Before we get started, a couple important points to keep in mind:

### 1. Avoid certain commands in a Rush repo

Rush installs all of your dependencies in a central folder, and then uses [symlinks](https://en.wikipedia.org/wiki/Symbolic_link) to recreate a "node_modules" folder for each of your projects.

**Do not use these NPM commands** because they will get confused by Rush's symlinks: `npm install`, `npm update`, `npm link`, `npm dedupe`, `npm prune`, etc.  (If you need to do that, first run `rush unlink` to delete the symlinks created by Rush.)

If you use `git clean -dfx` to clean up your folder, be aware that it handles symlinks poorly.  To avoid trouble, always run `rush unlink` before using `git clean -dfx`.   


### 2. If you suspect your install is corrupted...   

Rush's package management commands are "incremental", which means they save time by skipping steps that appear to be unnecessary.  Since Rush runs in automated environments, it has many safeguards to ensure these checks are accurate.  But when debugging and tinkering with packages, sometimes your NPM "node_modules" folder can get into a bad state, causing strange errors.

If you suspect your install is corrupted, try running `rush install --full-clean`.  It will clean out your folders, force a full reinstall of your packages, and usually get you back into a good state.


## Typical pull -> install -> build

In a Rush repo, your basic daily workflow will look like this: 

```sh
# Pull the latest changes from Git
$ git pull

# Check to see if the dependencies changed for any of your projects.
# If so, "rush install" will install them; otherwise, it skips.
$ rush install

# (Note that "rush install" automatically runs "rush link" to create
# your symlinks.)

# Do a clean rebuild of everything
$ rush rebuild

# After making some changes, rebuild just one project
$ cd ./my-project
$ gulp
```

## Updating a package.json file

Let's say you need to add a new dependency on a library "**example-lib**".  Without Rush, you would do something like this:  `npm install --save example-lib`.  Currently Rush doesn't have a handy command for this (it's in our backlog).  So for now, you will need to edit package.json manually, which means you need to determine the latest version of **example-lib**.

A quick way to do that is to use a scratch NPM project:
```sh
# Create a scratch project for experimenting with NPM
$ md scratch
$ npm init
$ npm install --save example-lib
```

Okay, let's say we open up **scratch/package.json** and find that NPM installed **example-lib** version 1.2.3.  For our real Rush project, we open **my-project/package.json** and manually add the dependency (or devDependency).  It will look something like this:

**my-project/package.json**
```json
{
  "name": "my-project",
  "version": "1.0.0",
  "dependencies": {
    "some-other-lib": "^2.3.4",
    "example-lib": "^1.2.3"
  }
}

```

After saving the file, then we need Rush to update your folder:

```sh
# Run "rush install" install the new dependency in your common folder.
$ rush install

# (Note that "rush install" automatically runs "rush link" to update
# your symlinks.)
```

Let's say `rush install` fails because **example-lib** is a new package for this repo.  In that case, it will tell you to run `rush generate`:

```sh
# (ONLY DO THIS STEP IF "rush install" TELLS YOU TO.)
# Because "rush install" failed, we need to run a full "rush generate"
$ rush generate

# The "rush generate" command will update your npm-shrinkwrap.json
# with the new dependencies.  We need to commit this change to Git:
$ git commit -m "Ran 'rush generate'"

```

## Upgrading to newer versions of your NPM packages

Rush maintains a principle that "builds should be deterministic."  We would never want two different people to run `rush install` and get different results.  That leads to frustrating problems (_"I dunno man, works fine on my PC!"_ or even worse _"What? I swear that everything built fine when I merged my PR!"_)  Rush uses NPM's [shrinkwrap feature](https://docs.npmjs.com/cli/shrinkwrap) to ensure installs are deterministic, and with [NPM 4](https://github.com/nodejs/node/blob/master/deps/npm/CHANGELOG.md#no-more-partial-shrinkwraps-breaking) it's now very reliable.

When you run `rush generate`, it deletes all the packages from your common folder and does a clean NPM install.  If your package.json file contains [SemVer](http://semver.org/) patterns (e.g. `"some-library": "^1.2.3"` or `"another-lib": ">=1.2.3 <2.0.0"`), then `rush generate` will upgrade you to the latest SemVer-compatible version.  This will show up in your pull request as a big diff for the file **common/config/rush/npm-shrinkwrap.json**.  We recommend you review these diffs, because they often help you to spot mistakes.

Rush does not yet have an integrated equivalent of `npm update` or [npm-check-updates](https://www.npmjs.com/package/npm-check-updates), so you if you want to update the SemVer patterns across all your package.json files, you'll need to use an external tool.  We do provide a command `rush check` that you can use to enforce consistent versions across all your projects, or just see a report of what's different.

## Faster ways to build

- **If you're only working on a few projects**: Let's say your Git repo contains 50 projects, but you really only work on the **widget** and and **widget-demo** projects.  You can ask Rush to build only those two projects, and the libraries they depend on:  `rush rebuild --to widget --to widget-demo`

- **If you changed a library**: Let's say your Git repo contains 50 projects, and you just fixed some bugs in the **widget** library.  You need to run unit tests for all the projects that use this library, and anything that depends on them, but it would be wasteful to rebuild everything.  To rebuild just the downstream projects:  `rush rebuild --from widget`   

- **Incremental builds**: (Experimental) If you're using **gulp-core-build** in your Gulpfile, the `rush build` command can examine your local changes and quickly determine which projects are affected by your change, and rebuild them only.  This is a very handy tool, but be aware that its change detection logic is unfinished and will miss some cases.  (For example, if you used `rush install` to update some dependencies, it won't realize this.)  In cases where `rush build` misses something, you can fall back to `rush rebuild`.

## Getting back to a clean state

After working with Rush, maybe you want to get back to a clean state, e.g. so you can zip up a folder.  Here's a couple commands to do that:

```sh
# Remove all the symlinks created by Rush:
$ rush unlink

# Remove all the temporary files created by Rush, including deleting all
# the NPM packages that were installed in your common folder:
$ rm -Rf ./common/temp/
```
