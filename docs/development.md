# Development

Use a Node.js version matching `package.json`: `^22.22.2 || ^24.15.0 || >=26.0.0`.

```sh
npm ci
npm run build
npm run check
npm test
```

Tests simulate Steam pages, responses, and binary metadata files using jsdom. They cover pagination, filters, metadata verification, ownership changes, confirmation, removal errors, rate limits, partial scans, reopening results, cancellation, candidate diagnostics, recovery after zero ownership overlap, post-cleanup states, malformed result values, keyboard focus, and explicit recovery after page errors. A regression test checks 269 pages with 1200 candidates and 495 confirmed licenses. They do not access a real Steam account or remove real licenses.

Edit `src/`, then run `npm run build` to regenerate the installable userscript. `npm run check` verifies syntax and checks that the generated file matches the sources. No build tools are required to install the script.

Supported metadata formats: `appinfo.vdf` versions 39–41 and `packageinfo.vdf` versions 39–40. A parser reference is linked in `src/metadata.js`. See [changes in 2.0](../CHANGELOG.md).
