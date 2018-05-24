## Prerequisites for building this repo

- **NodeJS 8 or newer**: We recommend to use [nvm](https://github.com/creationix/nvm) (for Mac/Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows) (for Windows) so that you can easily switch between different NodeJS engine verisons.  When installing NodeJS, make sure to first uninstall any previous versions and clean up their files.  See [FAQ: After installing Rush, why am I stilling see the old version?](https://github.com/Microsoft/web-build-tools/wiki/Rush-~-FAQ#after-installing-rush-why-am-i-stilling-see-the-old-version) for more about this.

- **Visual Studio Code** (recommended):  You can use any editor, but we suggest [VS Code](https://code.visualstudio.com).  It's great!

- **Update your global packages**:  If you are using NPM, you would run these commands:

```
C:\>npm install -g npm    <-- optional, may require admin command prompt
C:\>npm install -g pnpm
C:\>npm install -g gulp
C:\>npm install -g @microsoft/rush
```

## Building this repo

We use the [Rush](http://rushjs.io) tool for building projects in the **web-build-tools** monorepo.  

1. Make sure you have the latest release of Rush:
```
C:\>npm install -g @microsoft/rush
```

2. Clone the repo:
```
C:\Repos>git clone https://github.com/Microsoft/web-build-tools
```

3. Use rush to install the package dependencies:
```
C:\Repos>cd web-build-tools
C:\Repos\web-build-tools>rush install
```

4. Rebuild all the projects in the repo:
```
C:\Repos\web-build-tools>rush rebuild
```

5. If you want to build just one project:
```
C:\Repos\web-build-tools>cd libraries\rush-core-library
C:\Repos\web-build-tools\libraries\rush-core-library>gulp
```

**Important**: You generally should **not** use the NPM tool when working in a Rush repo.  See the [Rush documentation](http://rushjs.io) for more information about this tool.

## Submitting a Pull Request

We welcome contributions!  To submit a feature for one of the **web-build-tools** projects, fork the repo and create a pull request.  If your PR primarily affects a single project, add the project name as a prefix to your PR title.  For example: "**[api-extractor] Added a new API feature**" or "**[node-core-libary] Fixed a bug in the library**".