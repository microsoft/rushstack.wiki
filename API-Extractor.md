![api-extractor](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/api-extractor-title.png)

**API Extractor** helps you build better [TypeScript](https://www.typescriptlang.org/) library packages.  Let's say your company has published an NPM package called "**awesome-widgets**" that exports many exciting classes and interfaces.  See if any of the following issues sound familiar...

- **Detecting minor/major versioning:** The [SemVer](http://semver.org/) standard defines any easy way to distinguish "patch", "minor", and "major" versions. This helps your consumers to understand the impact of updating.  When it's time for you to publish a new release, how do you know if it was "patch" or "minor"?  For active projects, the API contract easily gets lost amidst all the implementation details.

- **Accidental breaks:** Your API consumers keep reporting that their code won't compile after a supposedly "minor" update.  To address this, you boldly propose that every **awesome-widgets** pull request must be approved by an experienced dev on your team.  But that proves unrealistic -- nobody has time to look at every single PR!  What you really need is a way to detect PRs that change API contracts, and flag them for review.  That would focus attention in the right place... but how to do that?

- **Missing exports:** Suppose the **awesome-widgets** package exports an API function `AwesomeButton.draw()` that requires a parameter of type `DrawStyle`, but somehow you forgot to export this enum.  When your consumers try to use the API, they can't specify a drawing style.  How to avoid these mistakes?

- **Accidental exports:** You meant for your`DrawHelper` class to be kept internal, but one day you realize it's exported by your package.  When you try to remove it, you find out that people are now relying on it.  How do we avoid this in the future?

- **Alpha/Beta graduation:**  You frequently release prototypes of new APIs that are not ready for prime time.  If you did a major SemVer bump every time you change them, the villagers would be after you with torches and pitchforks.  A better approach is to designate certain classes/members as "**alpha**" quality, then promote them to "**beta**" and finally to "**public**" when they're mature.  But how to indicate this to your consumers?  (And how to detect scoping mistakes?  A "public" function should never return a "beta" type.)

- **Online documentation:**  You have faithfully annotated each TypeScript member with nice [JSDoc](http://usejsdoc.org/) descriptions.  Now that your library is published, you should probably set up [a nicely formatted](https://dev.office.com/sharepoint/reference/spfx/sp-page-context/cultureinfo) API reference.  Which tool should we use to generate that?  (What!?  There aren't any good ones!?)

**API Extractor** provides a generalized solution for all these needs.  It is invoked at build time by your toolchain and leverages the TypeScript compiler API to analyze your code.
