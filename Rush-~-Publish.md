# How to use Rush in your build flow to automate publishing of updated packages

There are two stages in a Rush publishing flow. The first stage is during development. Developers are asked to provide change files to track changes that deserve a space in change log. The second stage is at publishing time. Rush can be used to gather all change files to increase version, update change log, and publish new packages to a npm registry. 

**Table of Contents**

- [Track Changes](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#track-changes)

    [How to enforce developers to provide change files](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#how-to-enforce-developers-to-provide-change-files)

    [How a developer generates change files](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#how-a-developer-generates-change-files)

- [Publish packages](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#publish-packages)

    [Dry run mode](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#dry-run-mode)

    [Publish mode](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#publish-mode)

- [Summary](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Publish#summary)

## Track Changes

Only changes to public packages need to be tracked. People can control which package should get published and which package should not get published in rush.json by specifying field [shouldPublish](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-Setting-up-your-repo). Once public packages have been defined, repo admins can enforce developers to provide change files if they have modified any public packages. Developers can use a tool to generate change files after answering a few questions.

### How to enforce developers to provide change files

    rush change -v

This command fails if a developer modifies a public package without providing related change files. It is recommended to add this command as a step of CI builds so that build fails when change files are missing.

### How a developer generates change files

    rush change

Running `rush change` will prompt a developer with a few questions and generate appropriate change files after questions have been answered. A change file contains what type of version increase this change needs and a description of the change. The change file should be committed with related changes into the repo. 

## Publish packages

    rush publish

When it is time to publish updated packages, `rush publish` is the command that increases package version and publish updated packages. It does quite a few things internally to make it happen: gather all change files to figure out what kind of version increase is needed, what packages need to have version increase, increase the versions of dependencies, clean up change files, and so on.  

This command should have its own build definition. So people can just trigger it to run when it is time to publish packages.

`rush publish` is configurable to serve difference purposes. For example, it supports a dry run mode so that the changes can be verified and tested before real publishing. More usage cases are listed here:

### Dry run mode

    rush publish -a

It does the whole process in a dry run mode which means the changes are not committed and packages are not really published. It is useful if you want to check if the version increases and change log updates look right for you.

    rush publish -a -b targetBranch

The same dry run mode. The only difference between this one and the previous one is that the changes are committed to the provided target branch. 

### Publish mode

There are extra parameters for configuring the publishing process: which registry to publish to, what token to use, and whether to include commit details.

    rush publish -a -b targetBranch -p

This command increases versions, commit changes to targetBranch, and publish packages to a registry based on environmental npm registry value.

    rush publish -a -b targetBranch -p -r registryUrl -n npmToken

In addition to what previous command can do, this command allows packages to be published to the specified registry with a specified npm token.

    rush publish -a -b targetBranch -p -r registryUrl -n npmToken --add-commit-details

In addition to what previous command can do, This command will include commit details in the change logs. 

## Summary

In summary, you can use Rush to automate the whole publishing flow for your repo. 