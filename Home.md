## May 15, 2017 - Rush 3 released!

_**This is a breaking change.  In order to upgrade, you must migrate your repo.**_  In the past, Rush updates have always been backwards compatible, but this time we're making a structural change that would be difficult to handle.  (We're planning a feature avoid this issue in the future, but it's not ready yet.)

### What's new in Rush 3

- **Streamlined workflow:**  Hurray!  You no longer need to run `rush generate` every time you modify a **package.json** file. Just run a simple `rush install`, and in most cases Rush will find what it needs in your existing shrinkwrap file.  You can even add new projects without running `rush generate`.  The `rush link` command now skips if nothing has changed.  Taken together, this eliminates a lot of hassle from your everyday Rush experience.

- **Simplified .gitignore**:  When setting a new repo, you no longer need to guess about which files to commit.  Every temporary file for Rush has been moved under **./common/temp**, so now a single .gitignore rule is all you need.

- **Simplified configuration**: We eliminated some obscure and deprecated settings, and consolidated Rush's config files in a single folder **./common/config/rush**.  (**rush.json** still goes at your repo root.)

- **Improved package approval**: The old "packageReviewFile" setting has been replace by two separate config files **browser-approved-packages.json** and **nonbrowser-approved-packages.json**.  (When the list was combined in a single file, people didn't realize there were two sections, so this solves that problem.)

- **Shorter command line**: We renamed some Rush command-line verbs:  `rush check` is now `rush scan`, and `rush check-versions` is now just `rush check`.

- **Infrastructure improvements**:  Better unit test coverage.  The change log data files were redesigned to support subset publishing (coming soon!).

## May 1, 2017 - api-extractor now supports symbol tables

