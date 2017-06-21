# June 20, 2017 - API Extractor now detects some common mistakes

The 2.2.0 release of **API Extractor** introduces some new warnings that may require some minor migration work when you upgrade.  In the past certain conventions were [[documented|API Extractor ~ AEDoc tags]] but easy to overlook in a review.  With this update, the tool catches some important mistakes and reports them as warnings.

You will now see a warning:

- If you forget to add a release tag for a package export
- If a definition is marked as `@internal` but is missing the underscore prefix
- If a definition was NOT marked as `@internal` but DOES have an underscore prefix
- If you use the `@summary` tag, which is not necessary for AEDoc

Lastly, constructors no longer require documentation.  Instead of flagging them as `(undocumented)`, a generic summary will be generated:  *"Creates a new instance of the ____ class"*


# May 15, 2017 - Rush 3 released!

_**This is a breaking change.  In order to upgrade, you must migrate your repo.**_  In the past, Rush upgrades have always been backwards compatible, but this time we made some structural changes that would be expensive to support.  (We're planning a future feature that will allow Rush to emulate old versions of itself, but it's not ready yet.)

_NOTE: If your repo hasn't been upgraded yet, you can use `npm install -g @microsoft/rush@2.5.0` to install the old version._

### What's new in Rush 3

- **Streamlined workflow:**  Hurray!  You no longer need to run `rush generate` every time you modify a **package.json** file. Just run a simple `rush install`, and in most cases Rush will find what it needs in your existing shrinkwrap file.  You can even add new projects.  Under this new model, _**you never need to run `rush generate` unless `rush install` explicitly tells you to**_.  This is a big change that eliminates a lot of hassle from your everyday Rush experience.

- **Simplified .gitignore**:  When setting a new repo, you no longer need to guess about which files to commit.  Every temporary file for Rush has been moved under **./common/temp**, so now a single .gitignore rule is all you need.

- **Simplified configuration**: We eliminated some obscure and deprecated settings, and consolidated Rush's config files in a single folder **./common/config/rush**.  (**rush.json** still goes at your repo root.)

- **Improved package approval**: The old "packageReviewFile" setting has been replace by two separate config files **browser-approved-packages.json** and **nonbrowser-approved-packages.json**.  (When the list was combined in a single file, people didn't realize there were two sections, so this solves that problem.)

- **Shorter command line**: We renamed some Rush command-line verbs:  `rush check` is now `rush scan`, and `rush check-versions` is now just `rush check`.

- **Infrastructure improvements**:  The `rush link` command now skips if nothing has changed.  The change log data files were redesigned to support subset publishing (coming soon!).  More operations use the AsyncRecycleBin optimization.  Better unit test coverage.

### Migration checklist

When upgrading a repo to use Rush 3:
1. Delete "common/package.json" and "common/temp_modules/..." and remove them from Git
2. Move your "npm-shrinkwrap.json" and (if needed) ".npmrc" files into the "common/config/rush" folder.
3. If you have a "pinnedVersions.json" file, rename it to "pinned-versions.json" and move under "common/config/rush" as well.
4. Delete the "commonFolder" and "useLocalNpmCache" settings from your **rush.json** file.
5. **If you use the "packageReviewFile" feature:** Split the review file into "browser-approved-packages.json" and "nonbrowser-approved-packages.json" files, and move them to "common/config/rush".  In rush.json, delete the "packageReviewFile" setting, and move your "reviewCategories" into an "approvedPackagesPolicy" block like this:
```json
  "approvedPackagesPolicy": {
    "reviewCategories": [ "first-party", "third-party", "prototype" ],
    "ignoredNpmScopes": [ "@types" ]
  },
```
6. Delete extraneous .gitignore rules from the old Rush; see [[Setting up your repo|Rush ~ Setting up your repo]] for a .gitignore example.
7. Rush "rush generate" again
8. If you have any tools that use **@microsoft/rush-lib**, you may need to update their code.


# May 1, 2017 - API Extractor now supports tables of constants

If you have a bunch of static functions, **API Extractor** generally recommends to put them inside a class object like this:

```typescript
/**
 * Some utilities for working with text strings.
 * @public
 */
export class Text {
  private constructor() { }

  /** Format a text string. */
  public static format(text: string, ...values: any[]): string;

  /** If the string is longer than maxLength, truncate it and add "..." at the end. */
  public static shortenWithElipsis(text: string, maxLength: number): string;
  /** The three dots ("..."). */
  public static ELIPSIS: string = '...';
}
```

Although TypeScript supports a `namespace` keyword, we currently recommend classes because they have several advantages:
- Ability to define properties with getters/setters
- Members are marked as const, whereas `export function` is [a function pointer](http://www.typescriptlang.org/play/#src=export%20namespace%20Text%20%7B%0D%0A%20%20export%20function%20format(text%3A%20string%2C%20...values%3A%20any%5B%5D)%3A%20string%20%7B%0D%0A%20%20%20%20return%20''%3B%0D%0A%20%20%7D%0D%0A%7D%0D%0A%0D%0AText.format%20%3D%20undefined%3B%20%2F%2F%20%3C--%20not%20an%20error%3F!%0D%0A).

However, for a table of string constants, this can be inefficient because `webpack`'s optimizer always bundles all the class members, even if most of them are unused.  To support this scenario, API Extractor now recognizes this syntax for simple tables of constants:

```typescript
/**
 * Constants for working with file paths.
 * @public
 */
export namespace PathConstants {
  /** The NPM package folder name. */
  export const nodeModulesFolder: string = 'node_modules';
  /** The NPM package configuration file name. */
  export const packageJsonFilename: string = 'package.json';
  /** The maximum folder depth supported by the tool. */
  export const MAXIMUM_FOLDER_DEPTH: number = 10; 
}
```
The generated API documentation will include the values of the constants.  Pretty handy!
