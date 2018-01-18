Step 1:
1. Get simple bundling working.
  1. browserify - every module gets wrapped in a function.
  1. rollup - everything goes into a single wrapping function.
1. Resolve dependencies, recurse the dependencies
  1. import v. require
  1. like this does https://github.com/MiguelCastillo/pulling-deps
  1. like this does https://www.npmjs.com/package/resolve

Step 2:
1. configurable pipeline for operations
1. minify

Later:
1. Shim node's imports
1. File watching