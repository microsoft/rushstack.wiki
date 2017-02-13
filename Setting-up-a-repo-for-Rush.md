Let's suppose we have 3 project folders, like this:

- **~/demo/application**:  your application, which depends on **lib1** and *lib2**
- **~/demo/lib1**: a library which depends on **lib2**
- **~/demo/lib2**: another library

We'll assume that each of these libraries builds using [gulp](http://gulpjs.com/).  (In principle Rush can work with any build system, since it only looks at your package.json file, but it's untested.)  For example, you might compile your application by invoking these commands:

```
$ cd ~/demo/application
$ npm install
$ gulp clean
$ gulp
```

## Step 1: Create rush.json
The first step is to create a config file "**~/demo/rush.json**".  It should conform to [rush-schema.json](https://github.com/Microsoft/web-build-tools/blob/master/rush/rush-lib/src/rush-schema.json).  It will look like this:

```json
{
  "commonFolder": "common",
  "rushMinimumVersion": "1.5.1",
  "npmVersion": "4.0.5",
  "nodeSupportedVersionRange": ">=6.9.0 <7.0.0",
  "useLocalNpmCache": true,

  "projects": [
    {
      "packageName": "application",
      "projectFolder": "application"
    },
    {
      "packageName": "lib1",
      "projectFolder": "lib1"
    },
    {
      "packageName": "lib2",
      "projectFolder": "lib2"
    }
  ]
}
```

Notes about options:

| JSON Field                 | Notes                                                                 |
| :------------------------- | :-------------------------------------------------------------------- |
| commonFolder               | The folder under **~/demo** where cross-project state will be saved. Generally it is recommended to leave this as **~/demo/common/**. The Rush convention is that every top-level directory contain a buildable NPM package; the "common" folder is the only exception. |
| rushMinimumVersion         | Specify your version of Rush here.  If developers have an old version, they will be asked to upgrade.  This ensures their Rush tool will support all the settings in your rush.json. |
| npmVersion                 | Rush will install and use this specific version of NPM when building. This is needed to get deterministic results, since the NPM tool has unpredictable quirks depending on its version. |
| nodeSupportedVersionRange  | This field tells developers which versions of the NodeJS engine to use for your repo, to minimize the time you waste with engine bugs.  We suggest to disallow NodeJS releases that are not [LTS](https://github.com/nodejs/LTS), since they frequently seem to have problems. |
| useLocalNpmCache           | Set to "true" if you will be building multiple Git repos simultaneously on the same PC (e.g. for a Travis build).  This is a workaround for race conditions in NPM's global cache. |
| packageName                | This must match the "name" field in the **package.json** file for your project. |
| projectFolder              | The folder for your project, relative to the repo root.  Typically this is the same as packageName, but if you use scopes (e.g. "@microsoft/rush") you probably will not include the scope. |

## Step 2: Run the first "rush generate"

The "**rush generate**" command is used to generate the common package, which in this example will be "**~demo/common/package.json**".  The common package is a fake configuration that requests the superset of every project's dependencies.  This is the magic that allows Rush to fetch everything via a single invocation of "npm install".

From anywhere under **~/demo**, run this command:
```
$ rush generate
```

Besides **~/demo/common/package.json**, a number of other files will be created:

| File(s)                     | Add to Git? | What it does                    |
| :-------------------------- | :---------- | :------------------------------ |
| common/node_modules/...     | No  | The installed packages.  This is a plain old "npm install" output, with no symlinks in this tree. |
| common/npm-cache/...        | No  | Temporary files created if you specified **useLocalNpmCache=true** above. |
| common/npm-local/...        | No  | Based on the **npmVersion** setting, Rush will install NPM in your home directory and create a symlink to it for each repo that requests it. |
| common/npm-tmp/...          | No  | Temporary files created if you specified **useLocalNpmCache=true** above. |
| common/temp_modules/...     | **YES** | Synthetic projects referenced by **common/package.json**.  Despite the "temp" wording, you MUST remember to commit these to Git. (Soon we will eliminate this requirement.) |
| common/rush-recycler/...    | No  | Used to speed up recursive deletes. |
| common/last-install.flag    | No  | Don't worry about this file.  It tracks the timestampe of the last successful "rush install". |
| common/npm-shrinkwrap.json  | **YES** | The NPM "[shrinkwrap](https://docs.npmjs.com/cli/shrinkwrap)" file. This ensures that if two developers pull the same checkpoint from Git, they will get the same results when they run "npm install." This is crucial to avoiding maddening issues with "I dunno -- it builds for me!". |
| common/package.json         | **YES** | The common package definition. |
| common/rush-link.json       | No  | Don't worry about this file.  It is created whenever you run "rush link", and read by later commands such as "rush build". |

## Step 3: Set up .gitignore

Based on the above, you might want to add something like this to your top-level **~/demo/.gitignore** file:
```
# Rush files
/common/last-install.flag
/common/local-npm
/common/npm-cache
/common/npm-local
/common/npm-tmp
/common/rush-link.json
/common/rush-recycler
package-deps.json
```

Note: When using Rush, we recommend not to define project-specific .gitignore files (e.g. don't create **~/demo/lib1/.gitignore**), unless you have rules that are very unique to a particular project.  When you are managing a large number of NPM packages, copying+pasting boilerplate config files increases your maintenance cost, because these files inevitably get out of sync with each other.

## Step 4
Commit the "rush generate" files to Git:
```
$ cd ~/demo
$ git add ./common/temp_modules/...
$ git add ./common/npm-shrinkwrap.json
$ git add ./common/package.json 
```
