Starting with Rush 4, if your tool chain has special modes or features, you can expose these as custom options or commands for the Rush tool.

## Defining custom commands and options

These are defined in the config file here:

  **common/config/rush/command-line.json**

Your config file should conform to the [command-line.schema.json](https://github.com/Microsoft/web-build-tools/blob/master/apps/rush-lib/src/data/command-line-configuration.schema.json).  Consider this sample:

```json
{
  "customCommands": [
    {
      "name": "check-copyright",
      "summary": "Ensure that all files have a copyright header",
      "documentation": "Ensures that all TS files have a copyright header"
    }
  ],

  "customOptions": {
    "--profile": {
      "optionType": "enum",
      "description": "Changes the build profile, affecting the build output",
      "associatedCommands": [ "build", "rebuild" ],
      "enumValues": [
        {
          "name": "vso",
          "description": "For running on CI servers"
        },
        {
          "name": "npm",
          "description": "For publishing to an NPM registry"
        }
      ]
    },

    "--color": {
      "optionType": "enum",
      "description": "Enable or disable colors in the build log, defaults to 'true'",
      "associatedCommands": [ "build", "rebuild" ],
      "defaultValue": "true",
      "enumValues": [
        {
          "name": "true",
          "description": "Displays colors in the build log"
        },
        {
          "name": "false",
          "description": "Disables all colors in build log, useful for CI builds"
        }
      ]
    },

    "--ship": {
      "optionType": "flag",
      "description": "Perform a production build, including minification and localization steps",
      "associatedCommands": [ "build", "rebuild" ],
      "shortName": "-s"
    },

    "--minimal": {
      "optionType": "flag",
      "description": "Perform a fast build, which disables certain tasks such as unit tests and linting",
      "associatedCommands": [ "build", "rebuild" ],
      "shortName": "-m"
    }
  }
}
```

You can define your own "commands" that are similar to Rush's built-in command verbs (e.g. `rush build`, `rush check`, etc).  By default, your commands are not parallelized -- they run one at a time.  You can set `"parallelized": true` to change this.  Custom commands normally run for every project in your **rush.json** file, however the `--to` and `--from` command-line parameters can be used select subsets similar to how `rush rebuild` works.

You can also define your own command-line "options".  An option can be associated with one or more commands via the `associatedCommands` list.  You can even add your options to Rush's own built-in commands.  Above we add the `--ship` option to the `rush build`.

Currently we support two kinds of `optionType`:  A "flag" is a simple switch such as `--ship`.  An "enum" requires an additional value which must come from a list of supported values, for example `--profile npm`.  In the future, more options types may be introduced.

## Using custom commands and options

Your custom definitions will appear in Rush's command-line help:

```
///
```

But how to implement them?  The commands correspond to script names in your **package.json** file.  Suppose it looks like this:

**example/package.json**
```json
{
  "name": "example",
  "version": "1.0.0",
  "main": "lib/index.js",
  "typings": "lib/index.d.ts",
  "scripts": {
    "check-copyright": "./node_modules/.bin/check-copyright",
    "build": "./node_modules/.bin/gulp"
  }
}
```

If we run `rush check-copyright --profile npm`, then Rush will try to invoke the "check-copyright" script like this:

```
./node_modules/.bin/check-copyright --profile npm
```

In other words, custom options are simply appended to the NPM script command line.  This means you will run into trouble if you try to use script bodies such as "rimraf lib/*" which don't understand your custom options.  This is by design.  If you want custom options, NPM's feature is fundamentally going to provide a poor experience, because it offers no way to validate or document these command-line options for your developers.  In the future, we plan to make rush the standard way to invoke these scripts, so that you can leverage Rush's command-line validation and documentation model.    


