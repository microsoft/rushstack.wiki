![rush](https://github.com/Microsoft/web-build-tools/blob/master/common/wiki-images/rush-logo.png)

A typical web project may consume hundreds of NPM packages, each developed
independently by a random stranger somewhere on the internet.  Each project
has its own Git repository, is conceptually self-contained, and tries to
maintain an API contract conforming to [SemVer](http://semver.org/).  When
there is a bug in one of these packages, a pull request is merged, the version
is bumped, and a new release is published.  The new release then begins a
slow propagation across the internet, as each downstream project upgrades
and reacts to any incompatibilities that may arise in a delightful symphony
of distributed collaboration.
