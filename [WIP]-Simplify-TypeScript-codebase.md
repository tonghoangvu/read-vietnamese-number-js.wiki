Review the compiled JavaScript code and see if it contains any complex constructs. This indicates the original TypeScript feature that won't compile to efficient JavaScript.

Make the TypeScript codebase most look like JavaScript with types, which means we try to not using complex TypeScript features as much as possible.
This will help newcomers find more easier to get in and make contribution.

For example, instead of using `as const`, just use `Object.freeze()`. Or not using enum.

---

We won't remove TypeScript in the near future, but rather simplify the use of its advanced features. We try to keep close to plain JavaScript as much as possible, with the support of JSDoc and basic typing.

Why:
- We still need TS to compile into ESM and CommonJS from a single codebase
- To generate declaration files (.d.ts), though TSC still can extract declaration data from JSDoc