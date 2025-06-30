## Integration Test Cases

### CDN should point to the ESM code by default

For example, when accessing https://unpkg.com/read-vietnamese-number@2.2.1 it should redirect to the ESM script at https://unpkg.com/read-vietnamese-number@2.2.1/dist/esm/index.js

Fixed issue: https://github.com/tonghoangvu/read-vietnamese-number/issues/44