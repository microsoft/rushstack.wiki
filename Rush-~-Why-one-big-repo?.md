_Everyone on the internet seems to be creating tiny GitHub repos.  Shouldn't I do that?_

Sure, if you're building little bricks, and you don't care too much about how they fit together.  But business software doesn't seem to go that way.  It's more like this:

Most people start out by building a single web application, not a bunch of libraries.  (You *use* libraries of course, and often seem to get burned when they upgrade, but let's pretend that's an unrelated problem.)  Your application grows and snowballs.  Then one day you need to share some code with a different project, and you realize you've got a big rat's nest.  Time to refactor!

Clearly you must split this thing up into manageable components.  NPM packages are the way to do that in JavaScript.  Looking around, the convention seems to be "**one GitHub repo for each NPM package.**"  During a heroic week or two, you create 10 Git repos, split up your code, and give it a try...

...but working with 10 Git repos turns out to be a big pain!  There are just so many headaches:

- **Tunnel vision**: If a colleague mostly does their work in repos #5 and #6, they seem to completely ignore pull requests from the other 8 repos.  New repos spring into existence every day without you even knowing about it.

- **Cascading publishing**: Propagating a fix from **lib3** down to your application project requires updating/building/publishing many Git repos in the right order:  **lib3** --> **lib2** --> **lib1** --> **application**.  When **lib3** has frequent churn, this becomes really tedious.  How will people even remember the right order to publish?

- **Downstream victims**: When Bob publishes a change to **lib3**, it can take a while before all downstream projects get upgraded to use it.  If there's a regression, it might be a week before Alice tries to run "npm update" in **lib1** and discovers the problem.  By then, maybe Bob has left for his backpacking trip across Europe.  Why should Alice shoulder the burden of fixing someone else's regression?  Seems like every time she upgrades, something is broken!

- **Linking madness**: The workaround is to use [npm link](https://docs.npmjs.com/cli/link) to symlink your **application** directly to **lib3** for testing.  But NPM creates symlinks via a global folder, which causes trouble if you need to work with multiple branches of **lib3** on the same laptop.  And with 10+ libraries, it's hard to remember what is symlinked to what.

The **"one repo per package"** model makes sense for internet projects because they're isolated projects, maintained by uncoordinated strangers.  (Also, a lot of them get very infrequent updates.)  Whereas in our example, everyone works at the same company, and the packages are part of an integrated architecture.  It's rare to change one piece without thinking about many others.  You start to advocate **"one Git repo per team"**, or ideally **"as few Git repos as possible to get the job done"**.

[Lots](https://medium.com/@bebraw/the-case-for-monorepos-907c1361708a) [of](https://danluu.com/monorepo/) [people](http://blog.shippable.com/our-journey-to-microservices-and-a-mono-repository) who build large scale business software seem to end up with all their code in one big "monorepo".  JavaScript is just the last guy to join the party.

The obvious big concern is BUILD TIMES.  JavaScript tools are relatively slow.  If one project takes 1 minute to build, and you have 75 projects, you could be looking at a ridiculous 75 minute build time.  It takes an industrial strength toolchain to cut that back down to something reasonable.  Rush is a big piece of our strategy.

Lastly, think about this:  Whenever you change to a library, you must rebuild any production components that consume it.  For business software, your company will have to pay for this

It's just a question of when.

