Let's suppose we have 3 project folders, like this:

- **~/demo/application**:  your application, which depends on **lib1** and **lib2**
- **~/demo/lib1**: a library which depends on **lib2**
- **~/demo/lib2**: another library

We'll assume that each of these libraries builds using [gulp](http://gulpjs.com/).  (In principle Rush can work with any build system, since it only looks at your package.json file, but non-Gulp scenarios currently need some work. Feel free to open a GitHub issue.)  For example, you might compile your application by invoking these commands:

```
$ cd ~/demo/application
$ npm install
$ gulp clean
$ gulp
```

## Step 1: Create rush.json
The first step is to create a config file "**~/demo/rush.json**".  It should conform to [rush-schema.json](https://github.com/Microsoft/web-build-tools/blob/master/apps/rush-lib/src/rush-schema.json).  Your config file would look like this:

```JavaScript
{
  // NOTE: Comments are allowed in all Rush config files :-)
  "rushMinimumVersion": "2.5.0",
  "npmVersion": "4.5.0",
  "nodeSupportedVersionRange": ">=6.9.0 <7.0.0",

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
| rushMinimumVersion         | Specify your version of Rush here.  If developers have an old version, they will be asked to upgrade.  This ensures their Rush tool will support all the settings in your rush.json. |
| npmVersion                 | Rush will install and use this specific version of NPM when building. This is needed to get deterministic results, since the NPM tool has unpredictable quirks depending on its version. |
| nodeSupportedVersionRange  | This field tells developers which versions of the NodeJS engine to use for your repo, to minimize the time you waste with engine bugs.  We suggest to disallow NodeJS releases that are not [LTS](https://github.com/nodejs/LTS), since they frequently seem to have problems. |
| packageName                | This must match the "name" field in the **package.json** file for the project. |
| projectFolder              | The folder for the project, relative to the repo root.  Typically this is the same as packageName, but if you use scopes (e.g. "@microsoft/rush") you probably will not include the scope. |

## Step 2: Run the first "rush generate"

From anywhere under **~/demo**, run this command:
```
$ rush generate
```

The "**rush generate**" command is used to generate the common shrinkwrap file, which in this example will be "**~demo/common/config/rush/npm-shrinkwrap.json**".  Generally you need to add all files in this folder to Git.

## Step 3: Update your .gitignore file

The npm will be used to install the "common package", which is a fake project that is never built; it is merely used to install all the dependencies.  It will go in **~demo/common/temp/** folder.  This entire folder should be ignored.  You can safely delete this folder; it will be regenerated whenever you run "**rush install**".

Make sure your [.gitignore](https://git-scm.com/docs/gitignore) file contains something equivalent to this:

```sh
# Ignore NPM package folders
node_modules

# Ignore Rush temporary files
/common/temp/** 
```

Note: When using Rush, we recommend to avoid project-specific **.gitignore** files (e.g. don't create **~/demo/lib1/.gitignore**), except for certain rules that are very unique to a particular project.  When you are managing a large number of NPM packages, copying+pasting boilerplate into each project increases your maintenance costs whenever global changes are needed.

## Step 4: Verify that it builds

Now, let's try building your project:

From anywhere under **~/demo**, run this command:
```
$ rush rebuild
```

If it worked, great! Proceed to Step 5.

If something failed, you may need to investigate.  Important points to keep in mind:
- **DO NOT USE NPM COMMANDS**.  While you are Rush-linked, you must NOT use commands like "**npm link**" or "**npm install**" inside a project folder.  (If you need to do that, first do "**rush unlink**".)
- It is safe to run Gulp commands in any project folder (e.g. "**gulp clean**" or "**gulp build**").  You don't need to do "**rush rebuild**" every time.
- If you edit any **package.json** files, you must run "**rush install**" afterwards.

Once you get a successful "**rush rebuild**", proceed to the next step.

## Step 5: Committing the output from "rush generate"
Commit the generated files to Git.  Something like this:

```
$ cd ~/demo
$ git add ./common/config/...
$ git add ./.gitignore
$ git commit -m "Hello, Rush!"
```

(Recall that nothing under "**/common/temp**" should get committed.)

## Next steps

That's the basics!  To read about more advanced **rush.json** configurations, see [[Rush policy settings]].

For your daily workflow of **pull --> install --> build --> commit**, see [[Everyday Rush commands]].
