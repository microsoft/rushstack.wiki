![rush](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/rush-logo.png)
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://aka.ms/rush

**Rush** makes life easier for JavaScript developers who build and publish many [NPM packages](https://www.npmjs.com/) at once.  Most people don't start out like that.  They start by building a single web application, not a library.  Over time the application grows and grows, until one day you need to share some code and realize that you're sitting in front of a big monolithic rat's nest.  Time to refactor!  It's obvious that you must split this thing up into manageable libraries with well-defined roles.  NPM packages are the way to do that in JavaScript.  Looking around, the convention seems to be "one GitHub repo for each package."  You create 10 Git repos and give it a try...

...but working with 10 repos turns out to be a big pain!  There are just so many headaches:

- **Tunnel vision**: If a colleague mostly does their work in repos #5 and #6, they seem to completely ignore pull requests from the other 8 repos.  Splitting into libraries was supposed to encourage reuse, but instead it's isolating people in their own silo.  New repos spring into existence every day without you even knowing about it.
- **Cascading publishing**: Suppose your application depends on **lib1**, which depends on **lib2**, which depends on **lib3**.  When you make a change to **lib3**, the fix won't actually reach the application until each repo is updated/built/published in the right order:  **lib3** --> **lib2** --> **lib1** --> **application**.  When **lib3** has frequent churn, this becomes really tedious.  How will people even remember the right order to publish?
- **Linking madness**: The workaround is to use [npm link](https://docs.npmjs.com/cli/link) to symlink your **application** directly to **lib3** for testing.  But NPM creates symlinks via a global folder, which causes trouble if you need to work with multiple branches of **lib3** on the same laptop.  Also, with 10+ libraries, it's hard to remember what is symlinked to what.
- **Downstream victims**: When Bob publishes a change to **lib3**, it can take a while before all downstream projects get upgraded to use it.  If there's a regression, it might be a week before Alice tries to run "npm update" in **lib1** and discovers the problem.  By then, maybe Bob has left for his backpacking trip across Europe.  Why should Alice shoulder the burden of fixing someone else's regresion?

### Rush to the rescue!

The **"one repo per package"** approach makes sense on the internet because they're operated by random, uncoordinated strangers.  Whereas in our example, everyone works at the same company, and their packages are part of a big architecture, not isolated utilities.  A better rule should be **"one Git repo per team"**, or perhaps **"as few Git repos as possible to get the job done"**.

If you're looking to consolidate many NPM packages into a central git repo, you came to the right place.  Rush is a fast, professional solution for managing this scenario.  We regularly build repos containing 50+ packages.  Here's some of the main features of Rush:

- **Dependency solver:** Rush automatically detects your dependency graph and builds your projects in the right order.  If two packages don't directly depend on each other, Rush parallelizes their build as separate NodeJS processes.  In practice this parallelism can actually be more effective than all those async functions in your single-threaded Gulpfile.
- **Subset and incremental builds:** If you only plan to work with a few projects from your repo, `rush rebuild --to <package>` can determine the subset of required dependencies and skip building everything else.  After making some changes, `rush build` can detect the incremental set of projects needed to get everything up to date again.
- **Cyclic dependencies:** If you have hammers that build hammer factory factories, Rush supports this too.
- **Automatic local linking:** In a Rush repo, all your projects are automatically symlinked to each other. You can immediately see the effects of a change without publishing anything at all.  From our example, Bob cannot merge his fix to **lib3** without passing a PR build that includes all downstream projects such as Alice's **lib1**.
- **Bulk publishing:** When it's time to do a release, Rush can detect which packages have changes, automatically bump all the appropriate version numbers, and run "npm publish" in each folder.  If you like, configure your server to automatically run "rush publish" every day.
- **Changelog tracking:** Each time a PR is created, you can require developers to provide a major/minor/patch log entry for the affected projects.  During publishing, these changes will be automatically aggregated into a nicely formatted [CHANGELOG.md](https://github.com/Microsoft/web-build-tools/blob/master/web-library-build/CHANGELOG.md) file.

### But what about...

#### Won't my NPM installs be slow?
You might be thinking: "Hmmm.. if my current install takes 3 minutes, and you want me to put 20 projects in one repo, won't that multiply my NPM install time to 60 minutes!?"  Nope.  Rush centralizes your dependencies in a "common" folder and runs "npm install" exactly once, with essentially the same install time as your original monolithic application.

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
