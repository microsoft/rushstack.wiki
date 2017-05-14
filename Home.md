# web-build-tools News

## 5/15/2017 Rush 3 released!

This is a major breaking change.  In order to upgrade, you must migrate your repo.  In the past, Rush upgrades have always been backwards compatible, but this release introduces a structural change that would be awkward to handle.  (We're planning a solution for that, which will avoid this in the future, but it's not ready yet.)

Major changes:
- **Streamlined workflow:**  You no longer need to run "rush generate" every time you modify a **package.json** file!  Just run a simple "rush install", and as long as the stuff you need is already in your shrinkwrap file, you should be good.  You can even add new projects without running "rush generate".  This is a major time saver!

- **Simplified .gitignore**:  No more guessing about which files should be added to Git.  All temporary files are now moved under **./common/temp**, so you only need one .gitignore rule!

- **Simplified configuration**: We eliminated a bunch of obscure and deprecated settings, and moved all of Rush's configuration into a single folder **./common/config/rush**.  (rush.json still goes at your repo root.)

- **Improved package approval**:  The old "packageReviewFile" setting has been replace by two separate config files **browser-approved-packages.json** and **nonbrowser-approved-packages.json**.  (When the list was combined in a single file, people didn't realize there were two sections, so this solves that problem.)

## 5/1/2017 api-extractor now supports symbol tables

