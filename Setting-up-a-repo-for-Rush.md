Let's suppose we have 3 project folders, like this:

- **~/demo/application**:  your application, which depends on **lib1** and *lib2**
- **~/demo/lib1**: a library which depends on **lib2**
- **~/demo/lib2**: another library

We'll assume that each of these libraries builds using [gulp](http://gulpjs.com/).  (In principle Rush can work with any build system, since it only looks at your package.json file, but it's untested.)  For example, you might compile your application by invoking these commands:

```
$ cd ~/demo/application
$ npm install
$ gulp clean
$ gulp
```

## Step 1: Create rush.json
The first step is to create a config file "**~/demo/rush.json**".  It should conform to [rush-schema.json](https://github.com/Microsoft/web-build-tools/blob/master/rush/rush-lib/src/rush-schema.json).  It will look like this:

```json
{
  "npmVersion": "4.0.5",
  "rushMinimumVersion": "1.5.1",
  "nodeSupportedVersionRange": ">=6.9.0 <7.0.0",
  "projects": [
    {
      "packageName": "application",
      "projectFolder": "application"
    },
    {
      "packageName": "lib1",
      "projectFolder": "lib1"
    },
    {
      "packageName": "lib2",
      "projectFolder": "lib2"
    }
  ]
}
```
