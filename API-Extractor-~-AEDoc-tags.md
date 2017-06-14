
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
  
## AEDoc Tags

### @alpha
### @beta
### @betadocumentation
### @deprecated
### {@inheritdoc}
### @internal
### {@link}
### @param
### @preapproved
### @public
### @readonly
### @returns
### @remarks
### @see
