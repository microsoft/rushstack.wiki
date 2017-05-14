# If you use gulp-core-build...

**API Extractor** is already integrated into Microsoft's **gulp-core-build** toolchain.  To enable it, you simply add config file to your project, like this:

**conf/api-extractor.json**<br/>
```json
{
  "enabled": true,
  "apiReviewFolder": "../common/reviews/api",
  "apiJsonFolder": "./lib",
  "entry": "src/index.ts"
}
```

The configuration settings in detail:

| Setting                    | What it does                    |
| :------------------------- | :------------------------------ |
| enabled                    | Whether the api-extractor task should run during the build. |
| apiReviewFolder            | Where to write the \*.api.ts output file.  This file should be tracked by git, and used to trigger a PR approval policy. |
| apiJsonFolder              | Where to write the \*.api.json output file, used to generate documentation. |
| entry                      | The TypeScript entry point.  This should match the "main" and "entry" fields in your **package.json** file (except that "entry" identifies the source file, not the target files).  |

That's it!  To see a working example, take a look at [config/api-extractor.json](https://github.com/Microsoft/web-build-tools/blob/master/core-build/gulp-core-build/config/api-extractor.json) for **gulp-core-build**.

# If you use a custom tool chain...

If you use some other approach for compiling your project, it's not difficult to adapt **api-extractor** by invoking its API.  Wherever your toolchain invokes the TypeScript compiler, you need to add some logic similar to what we do in [ApiExtractorTask.ts](https://github.com/Microsoft/web-build-tools/blob/master/core-build/gulp-core-build-typescript/src/ApiExtractorTask.ts).

In its simplest form, the API Extractor is executed like this:

```TypeScript
import { Extractor,
  IExtractorOptions,
  IExtractorAnalyzeOptions,
  ApiFileGenerator,
  ApiJsonGenerator } from '@microsoft/api-extractor';

// Set up your TypeScript compiler options
const compilerOptions: ts.CompilerOptions = {
  target: ts.ScriptTarget.ES5,
  module: ts.ModuleKind.CommonJS,
  moduleResolution: ts.ModuleResolutionKind.NodeJs,
  experimentalDecorators: true,
  jsx: ts.JsxEmit.React,
  // Wherever your package.json file is:
  rootDir: '../../some-project',
  typeRoots: ['./'] // We need to ignore @types in these tests
};

// Create the extractor object
const extractor: Extractor = new Extractor({
  compilerOptions: compilerOptions
});

// Invoke the compiler engine to perform semantic analysis, and then
// build up the API Extractor data set:
extractor.analyze({
  // The entry point for your project
  entryPointFile: '../../some-project/src/index.ts',
  // Any other implicitly included files, e.g. typings/tsd.d.ts is sometimes needed here
  otherFiles: []
});

// Write the API file output
const apiFileGenerator: ApiFileGenerator = new ApiFileGenerator();
apiFileGenerator.writeApiFile('../../some-project/lib/some-project.api.ts', extractor);

// Write the API JSON file output
const apiJsonGenerator: ApiJsonGenerator = new ApiJsonGenerator();
apiJsonGenerator.writeJsonFile('../../some-project/dist/some-project.json', extractor);

```

For runnable examples, take a look at the [unit tests for the generators](https://github.com/Microsoft/web-build-tools/tree/master/libraries/api-extractor/src/generators/test).
