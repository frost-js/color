# Contributing to Frost Color

Use Node.js 24.15 or later in the 24.x line, or Node.js 26 or later. From the repository root, install the dependencies and run the checks.

```sh
npm ci
npm run lint
npm test
```

`npm test` runs Vitest against the source files. Run `npm run test:coverage` to write reports to `coverage/` and `npm run build` to rebuild the distribution bundles.
