The  [rush-schema.json](https://github.com/Microsoft/web-build-tools/blob/master/rush/rush-lib/src/rush-schema.json) defines some additional settings you can specify in **rush.json**.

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
