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
The first step is to create a config file "**~/demo/rush.json**".  It should conform to [rush.schema.json](https://github.com/Microsoft/web-build-tools/blob/master/apps/rush-lib/src/rush.schema.json).  Your config file would look like this:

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
      "projectFolder": "lib1",
      "shouldPublish": true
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
| shouldPublish              | If true, then this package will be published when running "rush publish", and changes will be detected for it when running "rush change". |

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

Rush will use the `scripts` section of your `package.json` to determine which scripts to run during a build. You should create both `clean` and `test` script. If your project does not have any tests, Rush will fallback to the `build` script. For example:

```json
{
  ...
  "scripts": {
    "clean": "gulp clean",
    "test": "gulp test"
  }
   ...
}
```

There are a few things to keep in mind when filling out these scripts:

* If you specify a single-word command like "gulp" or "make", Rush will look for the program in the `common\temp\node_modules\.bin` folder. If it can't find it, Rush will default to whatever is on the Path.

* If you want a script to perform a no-op, simply enter a blank quote (e.g. "")

* Rush always runs "clean" before "test"

* If the command returns a non-zero error code, Rush will assume there was a failure and will block downstream builds.

* If the command writes to standard error, Rush will assume something bad occurred, but (unless you are using `--production`) will continue building downstream projects. These will be reported at the end of the build.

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

## Step 6: Enabling automated builds

When you set up a PR build definition for continuous integration, the automated script can run essentially the same commands that a developer invokes manually.  But there are some additional options that you may find useful.  A typical script might be more like this sequence:

```sh
# Fetch the master branch
$ git fetch origin master:refs/remotes/origin/master -a

# (optional) Fail if the developer didn't create a required change log.
# By "fail", we mean that the script will stop because Rush returned
# a nonzero exit code.
$ rush change -v

# (optional) Fail if the developer introduced an inconsistent version
$ rush check

# Install NPM packages in the common folder, but don't automatically do "rush link"
$ rush install --no-link

# Run "rush link" explicitly, so your CI system can measure it as a separate step
$ rush link

# Do a full clean production build, showing detailed logs in realtime
$ rush rebuild --verbose --production
```

Your script will also need to install the right version of the Rush tool somehow.  We maintain a script [InstallRushOnlyIfNeeded.js](https://github.com/Microsoft/web-build-tools/blob/master/common/scripts/InstallRushOnlyIfNeeded.js) that you might find useful.

For a simple real world example, take a look at the [Travis script](https://github.com/Microsoft/web-build-tools/blob/master/.travis.yml) for **web-build-tools**.

## Next steps

That's the basics!  For your daily workflow of **pull --> install --> build --> commit**, see [[Everyday commands|Rush ~ Everyday commands]].

For some advanced features you can enable, see [[Enabling policies|Rush ~ Enabling policies]].
