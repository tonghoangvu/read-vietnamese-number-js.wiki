## Integration Test Cases

### Bundle

Inspect the bundle structure: README.md, LICENSE, package.json at root, dist/esm|cjs/<files>, bin/cli.js

Test code example xem có tương thích bằng JS không, đừng dùng TS.

Test npx command

### Dataset

Test general cases:

- Numbers smaller than 100
- Fractional numbers
- Very large numbers
- Edge cases

### CDN should point to the ESM code by default

For example, when accessing https://unpkg.com/read-vietnamese-number@2.2.1 it should redirect to the ESM script at https://unpkg.com/read-vietnamese-number@2.2.1/dist/esm/index.js

Fixed issue: https://github.com/tonghoangvu/read-vietnamese-number/issues/44

### JS module system compatibility

In node, when `require()` with type: commonjs -> work. When `import` with type: module it works.

In browser and import ESM from CDN -> work.

Version constraints:
- Minimum node version (should put to package.json too): test on multiple node.js version with GA matrix: Node 12 min
- Minimum JS version: ES6

Security testings:
- npm audit
