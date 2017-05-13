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

