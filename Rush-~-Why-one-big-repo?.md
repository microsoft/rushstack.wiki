Most people start out by building a single web application, not a bunch of libraries.  Over time, the project grows until one day you need to share some code, and realize that you project is a big monolithic rat's nest.  Time to refactor!

It's obvious that you must split this thing up into manageable libraries.  NPM packages are the way to do that in JavaScript.  Looking around, the convention seems to be "**one GitHub repo for each NPM package.**"  One weekend, you create 10 Git repos, heroically split up your code, and give it a try...

...but working with 10 Git repos turns out to be a big pain!  There are just so many headaches:

- **Tunnel vision**: If a colleague mostly does their work in repos #5 and #6, they seem to completely ignore pull requests from the other 8 repos.  New repos spring into existence every day without you even knowing about it.

- **Cascading publishing**: Propagating a fix from **lib3** down to your application project requires updating/building/publishing many Git repos in the right order:  **lib3** --> **lib2** --> **lib1** --> **application**.  When **lib3** has frequent churn, this becomes really tedious.  How will people even remember the right order to publish?

- **Downstream victims**: When Bob publishes a change to **lib3**, it can take a while before all downstream projects get upgraded to use it.  If there's a regression, it might be a week before Alice tries to run "npm update" in **lib1** and discovers the problem.  By then, maybe Bob has left for his backpacking trip across Europe.  Why should Alice shoulder the burden of fixing someone else's regression?

- **Linking madness**: The workaround is to use [npm link](https://docs.npmjs.com/cli/link) to symlink your **application** directly to **lib3** for testing.  But NPM creates symlinks via a global folder, which causes trouble if you need to work with multiple branches of **lib3** on the same laptop.  Also, with 10+ libraries, it's hard to remember what is symlinked to what.

The **"one repo per package"** model makes sense for internet projects because they're self-contained and maintained by uncoordinated strangers.  Whereas in our example, everyone works at the same company, and the packages are part of an integrated architecture.  A better rule should be **"one Git repo per team"**, or perhaps **"as few Git repos as possible to get the job done"**.

If you're looking to consolidate many NPM packages into a common git repo, you came to the right place!  Rush is a fast, professional solution for managing this scenario.  We regularly build repos containing 70+ NPM packages.