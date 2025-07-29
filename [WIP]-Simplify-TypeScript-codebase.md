Review the compiled JavaScript code and see if it contains any complex constructs. This indicates the original TypeScript feature that won't compile to efficient JavaScript.

Make the TypeScript codebase most look like JavaScript with types, which means we try to not using complex TypeScript features as much as possible.
This will help newcomers find more easier to get in and make contribution.

For example, instead of using `as const`, just use `Object.freeze()`. Or not using enum.