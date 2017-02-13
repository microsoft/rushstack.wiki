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

## allowedEmailRegExps: Keeping private e-mail addresses out of the GitHub history

## packageReviewFile: Requiring approval when new NPM dependencies are introduced
