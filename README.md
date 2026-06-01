# Minimal repro: "two different versions of @playwright/test" under aspect_rules_js

Running `@playwright/test` via `aspect_rules_js`'s generated `playwright_test`
bin rule fails at runtime with:

```
Error: Playwright Test did not expect test.describe() to be called here.
- You have two different versions of @playwright/test. This usually happens
  when one of the dependencies in your package.json depends on @playwright/test.
    at TestTypeImpl._describe (.../playwright/lib/common/testType.js:114:24)
```

…even though there is only **one** `@playwright/test` in the dependency graph
and a single trivial spec that imports nothing but `@playwright/test`.

## Versions

- bazel 8.6.0 (bzlmod)
- aspect_rules_js 3.1.2
- rules_playwright 0.5.3
- @playwright/test / playwright 1.53.2
- Node 22.17.1
- pnpm 10.17.0

## Reproduce

```sh
pnpm install
bazel test //:test
```

Expected: the test passes.
Actual: `FAIL` with "two different versions of @playwright/test".

## What was ruled out

The error is **not** caused by duplicate packages or mismatched resolution:

- The dependency graph has exactly one `@playwright/test` and one `playwright`.
- From both the runner context (`playwright.config.ts`) and the spec context
  (`tests/example.spec.ts`), `require.resolve('@playwright/test')` and
  `import.meta.resolve('@playwright/test')` return **byte-identical** absolute
  paths / `file://` URLs:
  - `.../node_modules/.aspect_rules_js/@playwright+test@1.53.2/node_modules/@playwright/test/index.{js,mjs}`
  - `.../node_modules/.aspect_rules_js/playwright@1.53.2/node_modules/playwright/test.{js,mjs}`
- `@playwright/test` and `playwright` both funnel their ESM (`*.mjs`) and CJS
  (`*.js`) entry points into the same CJS `playwright/test.js`, so there is no
  genuine dual-package fork in the packages themselves.

## Smoking gun

Disabling aspect_rules_js's Node `fs` realpath patch makes the
"two different versions" error disappear:

```sh
bazel test //:test --test_env=JS_BINARY__PATCH_NODE_FS=0
```

With the patch off you instead get "No tests found" — the same patch is what
lets Playwright's directory walker see the symlinked runfiles tree — but the
duplicate-instance error is gone. This points at the rules_js `fs.cjs`
realpath guard (which deliberately stops resolving symlinks at the
runfiles/execroot boundary) interfering with Node's ESM↔CJS module identity
tracking for `@playwright/test`.
