## \*.d.ts rollup without trimming

If you want to create a \*.d.ts rollup for your project, add a "dtsRollup" block to your **api-extractor.json** config file like this:

**api-extractor.json**<br/>

```javascript
{
  "$schema": "https://dev.office.com/json-schemas/api-extractor/api-extractor.schema.json",
  "compiler" : {
    "configType": "tsconfig",
    "rootFolder": "."
  },
  "project": {
    "entryPointSourceFile": "lib/index.d.ts"
  },
  "dtsRollup": {
    "enabled": true,
    "trimming": false
  }
}
```

> **NOTE:** If you are using **gulp-core-build**, simply set `generateDtsRollup=true` instead of making the above changes.



You also need to make sure your **package.json** file has a `typings` field that points to your rollup target file (not the original entry point such as **lib/index.d.ts**).  And you need to add a `tsdoc` field.  For example:

**package.json**<br/>

```javascript
{
  "name": "my-project",
  "version": "1.0.0",
  "main": "dist/my-project.js",
  "typings": "dist/my-project.d.ts",
  "tsdoc": {
    "tsdocFlavor": "AEDoc"
  },
  "scripts": {
    "build": "node build.js"
  },
  "devDependencies": {
    "@microsoft/api-extractor": "^5.6.1"
  }
}
```

When you invoke **API Extractor**, it should now generate the **dist/my-project.d.ts** file as part of its output.  For a working example, take a look at the [build-tests/api-extractor-test-01](https://github.com/Microsoft/web-build-tools/tree/master/build-tests/api-extractor-test-01) project.

To learn about other configuration options that control the rollups, see the [IExtractorDtsRollupConfig](https://github.com/Microsoft/web-build-tools/blob/master/apps/api-extractor/src/extractor/IExtractorConfig.ts) interface documentation.



