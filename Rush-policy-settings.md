The  [rush-schema.json](https://github.com/Microsoft/web-build-tools/blob/master/rush/rush-lib/src/rush-schema.json) JSON schema defines some additional settings you can specify in **rush.json**.

## projectFolderMinDepth: Controlling folder size

Rush repositories can grow very big.  We currently build around 75 projects in the SPFx git repository at Microsoft.  When you have lots of projects (and maybe several repositories), it's very useful to impose a rigorous structure that makes it immediately obvious which folders contain buildable projects.  We suggest a convention like this:

- In the repo, top-level folders are "category folders" (e.g. "**~/demo/libraries**")
- Project folders are always nested under a category folder (e.g. "**~/demo/libraries/lib1**")
- A project folder must always be at the second level (e.g. we forbid nesting such as "**~/demo/libraries/lib1/lib2**")
- Cross-project files are always stored in the common folder (e.g. "**~/demo/common/docs**", "**~demo/common/scripts**", etc.)
- There are no exceptions to these rules

If we want to adopt this policy for our demo repo, we can move the projects into category folders like this:

  **~/demo/apps/application**<br/>
  **~/demo/libraries/lib1**<br/>
  **~/demo/libraries/lib2**<br/>

...and then enforce that projects must be a the second level using these settings in **~/demo/rush.json**:

```JavaScript
  // The minimum folder depth for the projectFolder field.
  // (The default value is 1, i.e. no slashes in the path name.)
  "projectFolderMinDepth": 2,
  // The maximum folder depth for the projectFolder field.
  // (The default value is 2, i.e. a single slash in the path name.)
  "projectFolderMaxDepth": 2,
```

## allowedEmailRegExps: Avoiding private e-mail addresses

Git requires every commit to be accompanied by a name and e-mail address.  However, there is no validation of these fields, and their defaults are pulled from a global setting on your PC that's easy to forget about.  When using Git for work, people often accidentally commit using an unintended e-mail address that looks... less than professional.  If the repo is hosted on GitHub, these e-mail addresses immediately become queryable via the GitHub REST API, easy pickings for unscrupulous spammers.  The privacy settings for your GitHub account don't affect "git commit".

Rush can help, though.  The "gitPolicy" setting in **rush.json** allows you to specify a list of acceptable e-mail patterns for a repository.  The patterns are regular expressions.  (Since they are inside a JSON string literal, note that backslashes must be double-escaped.)

```JavaScript
  "gitPolicy": {
    // A list of regular expressions describing allowable e-mail patterns
    // for Git commits.  They are case-insensitive anchored JavaScript RegExps.
    // Example: ".*@example\\.com"
    "allowedEmailRegExps": [
      // Require GitHub scrubbed e-mails
      "[^@]+@users\\.noreply\\.github\\.com"
    ],

    // An example valid e-mail address for "Mr. Example" that conforms to one
    // of the allowedEmailRegExps.  Example: "mr-example@contoso.com"
    "sampleEmail": "mrexample@users.noreply.github.com"
  },
```

Whenever the developer runs "rush install", Rush will check that their e-mail address follows one of the patterns.  If not, it displays a warning like this:

```
$ rush install
Rush Multi-Package Build Tool

Checking Git policy for this repository.

Hey there!  To keep things tidy, this repo asks you to submit your Git commmits
using an e-mail like this pattern:

    [^@]+@users\.noreply\.github\.com

...but yours is configured like this:

    Bob <bobbles@somewhere.sketchy.int>

To fix it, you can use commands like this:

    git config --local user.name "Mr. Example"
    git config --local user.email "mrexample@users.noreply.github.com"

Aborting, so you can go fix your settings.  (Or use --bypass-policy to skip.)
```

## packageReviewFile: Approving new NPM dependencies

Are there certain people on your team who constantly find interesting new libraries and add them to your package.json?  This can quickly get out of hand, especially in environments that require legal or security reviews for new dependencies.  The **packageReviewFile** feature allows you to detect when new NPM dependencies are introduced.

Since different levels of scrutiny are often required (e.g. for a shipping product, versus an intern project, versus an internal library), we define "review categories".  This allows us to approve a package once for an entire category of projects, while still being alerted when the dependency is used somewhere else.

Continuing the example scenario from [[Setting up a repo for Rush]], here's how we would update **rush.json** to define some review categories for "published" versus "internal" projects:

```JavaScript
{
  "commonFolder": "common",
  "npmVersion": "4.0.5",
  "rushMinimumVersion": "1.5.1",
  "nodeSupportedVersionRange": ">=6.9.0 <7.0.0",
  "useLocalNpmCache": true,

  // These categories are used for the "reviewCategory" setting below.
  "reviewCategories": [ "published", "internal" ],
  // Where to put the the package review file.
  "packageReviewFile": "common/package-dependencies.json",

  "projects": [
    {
      "packageName": "application",
      "projectFolder": "application",
      "reviewCategory": "internal"
    },
    {
      "packageName": "lib1",
      "projectFolder": "lib1",
      "reviewCategory": "internal"
    },
    {
      "packageName": "lib2",
      "projectFolder": "lib2",
      "reviewCategory": "published"
    }
  ]
}
```

NOTE: Currently, the **packageReviewFile** file is not automatically created.
You will need to create the file manually by pasting some text like this:

**~/demo/common/package-dependencies.json**:
```JavaScript
{
  "nonBrowserPackages": [],
  "browserPackages": []
}
```

After setting up this file, run "rush generate" to populate it.  The file will get rewritten with content like this:

```JavaScript
// DO NOT ADD COMMENTS IN THIS FILE.  They will be lost when the Rush tool resaves it.
{
  "nonBrowserPackages": [
    {
      "name": "@microsoft/gulp-core-build",
      "allowedCategories": [ "internal" ]
    },
    {
      "name": "@microsoft/node-library-build",
      "allowedCategories": [ "internal", "published" ]
    },
    {
      "name": "gulp",
      "allowedCategories": [ "internal", "published" ]
    }
  ],
  "browserPackages": []
}
```

For example, this file is showing that the external dependency **@microsoft/gulp-core-build** was found in the package.json file for an "internal" project (let's say **~/demo/lib1**) but not any "public" project (such as **~/demo/application**).

In addition to the categories, note that the above file is separated into "nonBrowserPackages" (for NodeJS development) and "browserPackages" (for use in a web page).  This provides an additional granularity, since the requirements are so different for those two environments.  Rush has no way to detect whether an NPM package is for the browser or not; to use this feature, you must manually move it to the other section and then run "rush generate" again.

#### How approvals work

Whenever "rush generate" is run, the state of this file will be broadened to match the current contents of package.json.  This file must be committed to Git.  When the developer creates a pull request, the PR diff can be used e.g. to trigger a special signoff.
