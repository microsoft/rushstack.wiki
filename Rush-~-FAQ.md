### All my projects in one big repo?  Is that a good idea?
_Answered in [[this article|Rush ~ Why one big repo?]]._

### Where do I send bug reports or feature requests?

Open a [GitHub issue](https://github.com/Microsoft/web-build-tools/issues) for the **web-build-tools** project.  Include "Rush" in your issue title.

### Won't my NPM installs be slow?
You might be thinking: "Hmmm.. if my current install takes 3 minutes, and you want me to put 20 projects in one repo, won't that multiply my NPM install time to 60 minutes!?"  Nope.  Rush centralizes your dependencies in a "common" folder and runs "npm install" exactly once, with essentially the same install time as your original monolithic application.

### Will Rush make my tooling nonstandard?
Nope!  Rush works within the existing systems and standards.  It just does things better and faster.
- Each project folder remains self-contained (no blurring of package boundaries)
- It's still possible to build any project without Rush; just do "npm install" and "gulp" as usual
- A project can be moved to a separate repo at any time, without any code changes; no commitment!

### Have you heard of Yarn or pnpm?
Yes, we're very interested in these tools!  They both promise to make "npm install" go a lot faster.  **Yarn** is a faster implementation of NPM's wacky node_modules layout, whereas **pnpm** replaces it with a different layout that greatly simplifies the install algorithm.  Since Rush runs "npm install" behind the scenes, and both of these tools are drop-in replacements for "npm install", it would be pretty straightforward for Rush to support them.  Unfortunately both tools seem to be not quite production ready -- last we checked, neither is able to successfully install our production repositories.  :-(  As soon as that changes, we'll certainly jump on board.
