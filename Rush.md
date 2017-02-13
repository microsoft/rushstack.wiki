![rush](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/rush-logo.png)
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://aka.ms/rush

**Rush** makes life easier for JavaScript developers who build and publish many [NPM packages](https://www.npmjs.com/) at once.  Most people don't start out like that.  They start by building a single web application, not a library.  Over time their application grows and grows, until one day you are sitting in front of a massive rat's nest of poorly factored components, and the need arises to share some code.  Time to refactor!  It's obvious that you must split this thing up into manageable libraries with well-defined purposes.  NPM packages are how you do that in JavaScript.  The convention seems to be "one GitHub repo for each package."  So you create 10 Git repos and give it a try...

It is a terrible experience!  There are just so many problems:

- **Tunnel vision**: If a person works mostly on repos 5 and 6, they tend to completely ignore pull requests from the other 8 repos.  Splitting your code into libraries was supposed to encourage reuse, but instead it's isolating each team in their own silo.
- **Cascading publishing**: Suppose your application depends on **lib1**, which depends on **lib2**, which depends on **lib3**.  When you make a change to **lib3**, your change won't actually ship in the application until you update/build/publish each repo in a choreographed order:  **lib3** --> **lib2** --> **lib1** --> **application**.  If you are actively working on **lib3**, this quickly becomes tedious.  How do you even remember the right order?
- **Linking madness**: The workaround is to use [npm link](https://docs.npmjs.com/cli/link) to symlink your *application** directly to **lib3**.  But this goes through a global folder, so you can't easily build two branches of **lib3** on the same laptop.  Also, with 10+ libraries, it's easy to forget what is linked to what.
- **Downstream victims**: When Bob publishes a change to **lib3**, it can take a while before all downstream projects get updated to use it.  If a regression or break occurs, it might be a week before Alice tries to run "npm update" in **lib1** and finds out that it's broken, at which point Bob has left for his backpacking trip across Europe.  That's not fair!

## Rush to the rescue!

The **"one repo per package"** approach makes sense for public NPM packages because they're developed by random, uncoordinated strangers on the internet.  A better rule should be **"one repo per team"**, or perhaps **"as few git repos as practically possible"**.  Rush allows you to consolidate many NPM packages in a single git repo:

- **Automatic local linking:** During development, your projects are locally symlinked to each other; you can immediately see the effects of a change without publishing anything.  Under this model, Bob cannot merge his fix to **lib3** without passing unit tests for all downstream projects.
- **Bulk publishing:** When it's time to publish your packages, Rush can detect which packages have changed, automatically bump all the appropriate version numbers, and run "npm publish" in each folder.
- **Changelog tracking:** Each time a PR is created, the change can be recorded using the Rush tool.  When packages are published, the changes are automatically aggregated into a nicely formatted [CHANGELOG.md](https://github.com/Microsoft/web-build-tools/blob/master/web-library-build/CHANGELOG.md) file.
- **Dependency solver:** Rush automatically detects your dependency graph and builds your projects in the right order.  When packages don't directly depend on each other, Rush executes their builds in parallel.
- **Incremental and subset builds:** If you make changes to a project, Rush can detect the minimal set of projects that need to be rebuilt.  If you have 5 different applications in your repo, you can say "just build these two applications" and it will figure out the minimal set of dependencies to build.
- **Cyclic dependencies:** If you have tools that are used to build themselves, Rush supports this too.

## But what about...

#### If I'm to building everything together, won't my installs be slow?
Now if you've used NPM, you're probably thinking skeptically: That sounds great, but if "npm install" typically takes 3 minutes, and I have 20 projects in one repo, that's going to be like 60 minutes of waiting before I can start compiling anything!?  Nope.  Rush collects all your dependencies into a "common" folder and runs "npm install" exactly once, with essentially the same install time as a single project.

#### Will Rush make my project nonstandard?
Nope:
- Each project folder remains self-contained, and does not reference any files outside of itself.
- Each project folder can still run "npm install" and "gulp" by itself, without the Rush tool.
- As such, any project can be moved to a separate repo at any time, without any code changes.

## Getting Started with Rush

- Converting a repo to use Rush
- Everyday commands in a rushified repo
