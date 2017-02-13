![api-extractor](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/api-extractor-title.png)

**API Extractor** helps you build better [TypeScript](https://www.typescriptlang.org/) library packages.  Let's say your company has published an NPM package called "**awesome-widgets**" that exports many exciting TypeScript classes and interfaces.  See if any of the following problems sound familiar...

- **Missing exports:** The **awesome-widgets** package exports an API function `AwesomeButton.draw()` that requires a parameter of type `DrawStyle`, but somehow you forgot to export this enum.  Whoops!  Your consumers won't be able to call the API.  How to avoid this kind of mistake?

- **Accidental exports:** You meant for your`DrawHelper` class to be kept internal, but one day you realize it's exported by your package.  Uh oh!  If any consumers are calling this API, they're going to complain when you remove it.  How do we avoid that in the future?

- **Detecting minor/major versioning:** The [SemVer](http://semver.org/) standard defines any easy way to distinguish "patch", "minor", and "major" versions. This helps your consumers to understand the impact of updating.  When it's time for you to publish a new release, how do you know if it was "patch" or "minor"?  For active projects, the API contract easily gets lost amidst all the implementation details.

- **Accidental breaks:** Not everyone is a SemVer guru, and your consumers keep complaining that their code won't compile after supposedly "minor" updates.  To address this, you boldly propose that every **awesome-widgets** pull request must be approved by an experienced dev on your team.  But that proves unrealistic -- nobody has time to look at every single PR!  What you really need is a way to detect PRs that change API contracts, and flag them for review.  That would focus attention in the right place... but how to do that?

- **Alpha/Beta graduation:**  You frequently release prototypes of new APIs that are not ready for prime time.  If you did a major SemVer increment every time they change, you'd be on version **awesome-widgets@231.2.3** by now, which would be absurd.  It would make more sense to designate certain classes/members as "**alpha**" quality, then promote them to "**beta**" and finally to "**public**" when you're ready to support them.  But how to indicate this to your consumers?  Also, how to to prevent scoping mistakes?  A "public" function should never return a "beta" type.

- **Online documentation:**  Your devs faithfully annotated each TypeScript member with nice [JSDoc](http://usejsdoc.org/) comments.  Now that your library is published, you should probably set up [a nice online API reference](https://dev.office.com/sharepoint/reference/spfx/sp-page-context/cultureinfo).  Which tool should we use to generate that?  What!?  There aren't any good ones!?

API Extractor provides a generalized API model that solves all these problems.  It is invoked at build time by your toolchain and leverages the TypeScript compiler API to analyze your code.
