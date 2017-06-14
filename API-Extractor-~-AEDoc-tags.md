
### Why not use JSDoc?

The [JSDoc](http://usejsdoc.org/) standard is designed around the needs of JavaScript, which is a different programming language from TypeScript.  The vast majority of JSDoc tags (e.g. `@abstract`, `@constructor`, `@class`, `@constant`, `@enum`, etc) convey information that is redundant when you have a type system.  To be as standard as possible, **API Extractor** originally adopted a relevant subset of JSDoc tags.  People were unsure which tags they were supposed to write, so we issued warnings for tags that weren't part of the supported subset.  We also had to invent new tags to handle problems outside the scope of JSDoc, such as API graduation and advanced documentation generation.  In the end, although **API Extractor's** "AEDoc" syntax attempts to follow JSDoc as much as possible, there were enough differences that it needed its own name.

Key goals of our "AEDoc" syntax:

* **Inspired by JSDoc** - but designed for TypeScript
* **Conservative** - we aim for ["one obvious way"](https://en.wikipedia.org/wiki/Zen_of_Python) versus [many equivalent notations](http://usejsdoc.org/tags-inline-link.html) for the same thing
* **Strict** - unsupported or misspelled tags are reported, not silently ignored
* **Errors for easily fixable issues** - e.g. a misspelled tag 
* **Warnings for nontrivial issues** - warnings are emitted in the API File so they can be tracked in Git, e.g. for missing documentation, unsupported type, etc
* **Back-end agnostic** - AEDoc does not ambiguously pass through HTML or Markdown codes inside comments; its syntax is suitable for publishing in multiple formats (e.g. HTML, Markdown, PDF, or a proprietary system)   
* **NPM aware** - API Extractor supports documenting a collection of NPM packages, with cross-references between packages

## AEDoc comment structure

Here's some sample AEDoc comments:

```javascript
/**
 * The base class for all widgets.
 * @remarks
 * For details, see {@link https://example.com/shpadoinkle | the Shpadoinkle standard}.
 * @public
 */
abstract class BaseWidget {
  /**
   * Draws the widget.
   * @param force - whether to force redrawing
   * @returns true, if drawing occured; false if already up to date
   */
  public draw(force: boolean): boolean {
    ...
  }
}

```

### Summary block

The preamble of a comment is referred to as the "summary block".  It should contain a short synopsis of your API item.  (JSDoc's `@summary` tag is not supported, [see here](#remarks) for details.)  **API Extractor** reports an error if your summary is too long; additional content should be moved to the optional `@remarks` section.  If the summary is missing or extremely short, the API item is flagged as "**undocumented**".

### Inline tags

Certain "[inline tags](http://usejsdoc.org/about-block-inline-tags.html)" accept parameters and must always be enclosed in curly braces ("`{`" and "`}`").  All other tags are called "**block tags**" and should never have curly braces.

### API item references

Certain tags such as `{@inheritdoc}` contain references to other API items.  

- For internal references, use:  `exportName.memberName` <br/>Example: `{@inheritdoc BaseWidget.draw}`<br/> The "`.memberName`" is optional and included e.g. if the API item is a member of a class or interface.

- For external references, use:  `@scopeName/packageName:exportName.memberName` <br/>Example: `{@inheritdoc @microsoft/widget-lib:BaseWidget.draw}` <br/> The "`@scopeName/`" and "`.memberName`" are optional.  The "`@scopeName/`" is used for [scoped NPM packages](https://docs.npmjs.com/misc/scope).

## AEDoc Release tags

The four release tags are:  `@internal`, `@alpha`, `@beta`, `@public`.  They are applied to API items such as classes, member functions, enums, etc.  **API Extractor** classifies each exported API item individually, according to its intended level of support: 

- **internal**: Indicates that an API item is meant only for usage by other NPM packages from the same maintainer.  Third parties should never use "internal" APIs.  (To emphasize this, their names are prefixed by underscores.)
- **alpha**: Indicates that an API item is eventually intended to be public, but currently is in an early stage of development.  Third parties should not use "alpha" APIs.  
- **beta**: Indicates that an API item has been released in an experimental state.  Third parties are encouraged to try it and provide feedback.  However, a "beta" API should NOT be used in production. 
- **public**:  Indicates that an API item has been officially released.  It is part of the supported contract (e.g. SemVer) for a package.  

> NOTE: TypeScript's `public`/`protected`/`private` keywords are unrelated to the AEDoc release tags.  For example, a member function will typically have the "`public`" TypeScript keyword regardless of whether it is classified as `@public` or `@internal` in the AEDoc comment.

When an API is first introduced, it typically starts as **alpha**.  As the design matures, it graduates from **alpha** --> **beta** --> **public**.  The **internal** designation is mainly used for plumbing problems, and usually never graduates.  (There is also a `@deprecated` tag, but it is an option that can be combined with any of the above tags.)

The release tag applies recursively to members of a container.  For example, if a class is marked as `@beta`, then all of its members automatically have this status; you do NOT need add the `@beta` tag to each member function.  However, you could add `@internal` to one of the functions, to classify it differently from the containing class.

Lastly, note that certain logical rules apply:  An `@public` function's return value cannot be an `@beta` type.  An `@public` class cannot inherit from an `@beta` base class, and so forth...
 
## AEDoc Tags

Here is a full listing of all currently supported AEDoc tags.

### @alpha

A release tag indicating that an API item is eventually intended to be public, but not yet ready for usage by third parties.  See [AEDoc Release tags](#aedoc-release-tags).

### @beta

A release tag indicating that an API item has been released in an experimental state, and should not be used in production.  See [AEDoc Release tags](#aedoc-release-tags).

### @betadocumentation
### @deprecated
### {@inheritdoc}
### @internal

A release tag indicating that an API item is not meant for usage by third parties.  See [AEDoc Release tags](#aedoc-release-tags).

### @internalremarks
### {@link}
### @param
### @preapproved
### @public

A release tag indicating that an API item has been officially released.  See [AEDoc Release tags](#aedoc-release-tags).

### @readonly
### @returns
### @remarks
### @see
