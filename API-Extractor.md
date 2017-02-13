![api-extractor](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/api-extractor-title.png)

**API Extractor** helps you build better library packages for the [TypeScript](https://www.typescriptlang.org/) language.  Let's say your company has created a reusable NPM package called "**awesome-widgets**" that exports many exciting TypeScript classes and interfaces.  See if any of the following problems sound familiar...

- **Missing exports:** Your package exports an API function `AwesomeButton.draw()` that requires a parameter of type `DrawStyle`, but this enum isn't actually exported by your package.  Whoops!  Your consumers won't be able to call this API.

- **Accidental exports:** Your `DrawHelper` class was intended to be kept internal, but one day you realize it is actually being exported by your package.  Uh oh!  If any consumers are calling this API, they're going to complain when you remove it.  How do we avoid that in the future?

- **Detecting minor/major versioning:** The [SemVer](http://semver.org/) standard defines any easy way to distinguish "patch", "minor", and "major" version, so your consumers understand the impact of version updates.  When it's time to publish a new release, how do we know which kind it is?  For active projects, this turns out to be pretty difficult since the API contract is lost amidst all that implementation.

- **Accidental breaks:** Your consumers keep complaining that their code won't compile after minor updates to your library.  You cleverly propose that an experienced dev must review ANY change affecting the signature of a public class.  But experienced devs don't have time to look at every PR!  How to automatically detect PRs that affect your API contract?

- **Alpha/Beta graduation:**  You often find yourself releasing prototypes of new APIs that are not ready for primetime.  If you did a major SemVer increment every time they change, you'd be on version **awesome-widgets@231.2.3** by now, and your consumers would be complaining.  If only there was a formal way to designate certain classes/members as "**alpha**" quality, then promote them to "**beta**" when they're reading for testing, and finally "**public**" when you're ready to support them.

- **Online documentation:**  Your devs have faithfully written tons of [JSDoc](http://usejsdoc.org/) comments for your TypeScript classes.  Now that your library is shipping, you're ready to set up [a nicely formatted API reference](https://dev.office.com/sharepoint/reference/spfx/sp-page-context/cultureinfo).  Which tool should we use to generate that?  What?!  All options for TypeScript are terrible!?

