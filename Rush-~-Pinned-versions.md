# Background

Rush works by creating a repo-level **common/temp/package.json**, which references specially-modified versions of each project's **package.json** file. NPM treats each of these "**\@rush/temp** scoped **package.json** files as a direct dependency. Typically, NPM will install all the direct dependencies first (at the root of the **node_modules** tree), and only then proceed to download the indirect dependencies. However, this means that the dependencies listed in the **common/temp/projects** are actually treated as an indirect dependency. This can result in some unfortunate behavior. For example, consider the following example:

The following projects exist in your repository:
```
A@2.0.0
  -> B@1.2.0
  -> C@100.0.0
```

The following packages exist in the registry:
```
B@1.2.0

B@1.3.0

C@100.0.0
  -> B@~1.2.0
```

If you ran a normal install in A, you would expect to have a **node_modules** folder which looks like this:

```
B@1.2.0
C@100.0.0
```

However, Rush _could_ also give you the following folder (this is non-deterministic and based on the order in which NPM installs things)

```
B@1.3.0
C@100.0.0
  -> B@1.2.0
```

Again, this occurs because Rush treats only "A" as a direct dependency. Since this behaviour is not in line with standard NPM, we added a mitigation known as "Implicitly Pinned Versions".

# Implicitly Pinned Versions

Due to the above issues, and in order to re-replicate the behaviour of a standard NPM install, Rush has a special feature to automatically ensure some packages are treated by NPM as direct dependencies. *This will only happen if the version specifier for the dependency is the exact same in every project!* If the specifier is different, it will not be treated as "implicitly pinned" and you may encounter the funky behaviour described above.

To take a look at the implicitly pinned dependencies, take a look at the **/common/temp/package.json** file. The implicitly pinned versions will be listed at the top of that file.

# Pinned Versions

You can also directly control pinned versions. This is particularly useful in certain cases where you want to control the version of an indirect dependency. Simply create a file called `common\evergreen.json` and list the files you wish to be pinned. For example:

```json
{
  "css-loader": "1.2.3"
}
```

For example, the `css-loader` package depends on `loader-utils` using a ~ range. In a patch version of `loader-utils`, a particular function which `css-loader` uses was deprecated. This resulted in lots of annoying error messages. We ended up indirectly pinning `loader-utils` to remove the error message while we waited for `css-loader` to be updated.

Another case to use pinned versions would be to reduce the instances of side-by-side versions (diamond dependencies), by ensuring that a single version is installed at the root.

*Note:* you likely should not use pinned versions to control indirect dependencies if you are planning to publish a package. In that case it would be more appropriate to add the dependency directly to that project's `package.json`.