![rush](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/rush-logo.png)
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://aka.ms/rush

**Rush** makes life easier for JavaScript developers who build and publish many [NPM packages](https://www.npmjs.com/) at once.  Most people don't start out like that.  They start by building a single web application, not a library.  Over time their application grows and grows, until one day need to share some code and realize you are sitting in front of a monolithic rat's nest.  Time to refactor!  It's obvious that you must split this thing up into manageable libraries with well-defined purposes.  NPM packages are the way to do that in JavaScript.  Looking around, the convention seems to be "one GitHub repo for each package."  You create 10 Git repos and give it a try...

...but working with 10 repos turns out to be painful!  There are just so many headaches:

- **Tunnel vision**: If a colleague mostly does their work in repos 5 and 6, they will completely ignore pull requests from the other 8 repos.  Splitting into libraries was supposed to encourage reuse, but instead it's isolating each person in their own silo.
- **Cascading publishing**: Suppose your application depends on **lib1**, which depends on **lib2**, which depends on **lib3**.  When you make a change to **lib3**, your change won't actually reach the application until each repo is updated/built/published in the right order:  **lib3** --> **lib2** --> **lib1** --> **application**.  When **lib3** has frequent churn, this becomes really tedious.  How will people even remember the right order to publish?
- **Linking madness**: The workaround is to use [npm link](https://docs.npmjs.com/cli/link) to symlink your **application** directly to **lib3**.  But NPM creates symlinks via a global folder, which causes trouble if you need to work with multiple branches of **lib3** on the same laptop.  Also, with 10+ libraries, it's hard to remember what is symlinked to what.
- **Downstream victims**: When Bob publishes a change to **lib3**, it can take a while before all downstream projects get updated to use it.  If there's a regression, it might be a week before Alice tries to run "npm update" in **lib1** and discovers the problem.  By then, maybe Bob has left for his backpacking trip across Europe.  Why should Alice shoulder the burden of investigating someone else's bug?

### Rush to the rescue!

The **"one repo per package"** approach makes sense for typical NPM packages because they're developed by random, uncoordinated strangers on the internet.  Whereas in our example, everyone works at the same company, and their packages are part of a big architecture, not isolated utilities.  A better rule should be **"one Git repo per team"**, or perhaps **"as few Git repos as possible to get the job done"**.

If you're looking to consolidate many NPM packages into a central git repo, you came to the right place.  Rush is a fast, professional solution for managing projects.  It regularly builds repos containing 50+ packages.  Some features:

- **Automatic local linking:** During development, your projects are locally symlinked to each other; you can immediately see the effects of a change without publishing anything.  Under this model, Bob cannot merge his fix to **lib3** without passing unit tests for all downstream projects such as Alice's **lib1**.
- **Bulk publishing:** When it's time to publish your packages, Rush can detect which packages have changed, automatically bump all the appropriate version numbers, and run "npm publish" in each folder.
- **Changelog tracking:** Each time a PR is created, the change can be recorded using the Rush tool.  When packages are published, the changes are automatically aggregated into a nicely formatted [CHANGELOG.md](https://github.com/Microsoft/web-build-tools/blob/master/web-library-build/CHANGELOG.md) file.
- **Dependency solver:** Rush automatically detects your dependency graph and builds your projects in the right order.  When packages don't directly depend on each other, Rush executes their builds in parallel.
- **Incremental and subset builds:** If you make changes to a few projects, Rush can detect what changed and do an incremental build of any dependent projects.  Also, if you have 5 different applications in your repo, you can say "only build these two applications" and Rush will determine the minimal subset of dependencies to build.
- **Cyclic dependencies:** If you have hammers that build hammer factory factories, Rush supports this too.

### But what about...

#### Won't my NPM installs be slow?
If you use NPM a lot, you're probably doing some math in your head: If my current install takes 3 minutes, and you want me to put 20 projects in one repo, won't that multiply my install time to 60 minutes!?  Nope.  Rush centralizes your dependencies in a "common" folder and runs "npm install" exactly once, with essentially the same install time as your original monolithic application.

#### Will Rush make my project nonstandard?
Nope!  Rush works within the existing systems and standards.  It just does things better and faster.
- Each project folder remains self-contained
- Each project folder can still build without Rush; just do "npm install" and "gulp" as usual
- A project can be moved to a separate repo at any time, without any code changes; no commitment!

# Getting Started

From your shell, install the tool like this:
```
$ npm install @microsoft/rush
```

To see the command-line help, do this:
```
$ rush -h
```

If you want to see a quick example of Rush in action, try running these commands:  :-)
```
$ git clone https://github.com/Microsoft/web-build-tools
$ cd web-build-tools
$ rush install
$ rush link
$ rush rebuild -q
```

Then take a look at these topics:
- [[Setting up a repo for Rush]]
- [[Everyday Rush commands]]
