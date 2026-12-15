# Security review — 2026-12-15

Reviewed local commit `9753b85` (`feat!: release 4.0.100`) on the existing
`dot/JSX-HTMX-repository-d9ae0778f0ae` branch. This is a shallow snapshot with
no configured remote. `gh api user --jq .login` reported no authentication;
remote GitHub work stopped. Current remote master and remote review artifacts
could not be verified. No prior security-review artifact was present in tracked
files or returned by focused Captain Memo searches. Recalled version/branch
context agrees with the local package version, but is not a substitute for a
remote comparison.

## Finding and fix

**High, conditional XSS: public factory bypassed default text escaping.**
At the reviewed commit, `src/index.ts:175` recursively serialized child arrays
and called `content.toString()` directly; `src/index.ts:219` returned function
component strings directly. Both paths accepted text without the sanitizer
used by automatic JSX. Applications passing untrusted text through these public
factory paths and serving the resulting HTML could therefore emit attacker
markup. Actual exploitation depends on a consuming application's data flow;
this repository contains no deployed application demonstrating that flow.

The fix uses the existing `htmlSanitizer` for scalar factory children and
component results. `src/jsx-runtime.ts:52` explicitly wraps already-sanitized JSX
children in `RawText` before calling the factory, preserving nested JSX and
preventing double escaping. `src/index.d.ts:28` allows explicit trusted
`RawText` component results, and its factory declaration documents escaping.
`test.mjs:46` and `test.mjs:63` add regression coverage for variadic and props
children, nested arrays, component strings, trusted markup, factory composition,
production/development JSX composition, and custom/disabled/trusted policies.

Compatibility impact: direct factory output remains a plain string. Nested
factory calls and factory components that previously returned HTML strings now
need explicit `raw()` around independently trusted markup. README.md:206
documents this migration. Automatic JSX composition retains its existing
behavior. Custom or disabled sanitization remains an explicit escape hatch.

## Other reviewed boundaries

- **Rendering and validation:** `src/index.ts:119` escapes ampersands and double
  quotes in double-quoted attributes; `src/index.ts:132` validates names before
  serialization. JSON htmx attributes use the same quoted-attribute boundary
  (`src/index.ts:139`). Automatic JSX escapes plain text and plain component
  results, preserving only explicit `RawText` and runtime `Node` instances
  (`src/jsx-runtime.ts:25`). No additional markup-boundary defect confirmed.
- **Executable contexts:** attribute escaping does not make URL schemes,
  event-handler code, htmx code bindings, or iframe `srcdoc` safe. `html` performs
  no context analysis (`src/index.ts:286`); script/style contexts and misplaced
  interpolation remain application trust boundaries. `css`, `js`, and `raw`
  deliberately return unescaped `RawText` (`src/index.ts:389`, `415`, `419`),
  including CSS object selectors/values. Closing HTML tags inside these inputs
  remain significant to browsers. README.md:213 now states these limits and
  prohibits request-object spreads and request-controlled global policies.
- **Auth and integrations:** no HTTP server, session implementation, route
  handlers, database, or authorization enforcement exists in this package.
  README examples include CSRF and bearer-token placeholders, SSE and WebSocket
  markup, and browser request hooks; these cannot establish server-side
  authorization. README.md:228 now explicitly requires independent validation,
  authentication, per-action/resource authorization, and applicable CSRF checks.
- **Components and plugins:** components are supplied function references
  invoked in-process (`src/index.ts:219`, `src/jsx-runtime.ts:44`), not sandboxed
  plugins. No filesystem/network plugin discovery, dynamic module imports, eval,
  or dependency runtime loading is implemented. Extension declarations and
  browser globals are types only; applications choose and load browser scripts.
- **Secrets:** tracked source/configuration review found placeholder tokens,
  not embedded credentials. Protected `.env`/key paths were not read. This is
  not a scan of inaccessible files, full Git history, or external secret stores.
- **Dependencies:** `package.json:66` and `package-lock.json` declare TypeScript,
  Node/undici types, htmx 4.0.0, and csstype 3.2.3; registry artifacts have
  integrity hashes. csstype is the sole required dependency and is used for
  declarations; htmx is optional at runtime and not bundled. No arbitrary
  git/URL dependencies or package lifecycle scripts are declared locally.
  Advisory status could not be established; no speculative upgrades made.
- **Containers:** no tracked container/orchestration configuration exists.
- **CI:** `.github/workflows/release.yml:8` grants read-only repository content
  and OIDC publication permission. It runs only for manual dispatch or published
  releases, installs from lockfile, and tests before provenance publication.
  No pull-request-triggered privileged job or embedded publish credential is
  present. Action references at lines 16–17 use mutable major tags; immutable
  SHA pinning is a remaining supply-chain hardening opportunity. Digests were
  not guessed while upstream access was unavailable. Repository release/OIDC
  trust settings cannot be assessed from these files.

## Verification and limitations

- PASS: `node --check test.mjs` and `git diff --check`.
- BLOCKED: `npm ci --ignore-scripts --no-audit --no-fund --fetch-retries=0
  --fetch-timeout=15000` failed with registry DNS `EAI_AGAIN`.
- BLOCKED: `npm test` stopped at build with `tsc: not found`. The added runtime
  tests, existing suite, and both production/development type checks have not
  executed. Node's built-in TypeScript transform fallback was also unavailable
  (`mode: transform` is unsupported in the installed Node 26.12.1).
- BLOCKED: `npm audit --json --fetch-retries=0 --fetch-timeout=15000` failed
  with registry DNS `EAI_AGAIN`; no clean advisory result is claimed.
- Browser parser/integration tests were unavailable; no browser test tooling is
  installed or declared. Full history and prior-review comparison unavailable
  as described above.

Changes are local and uncommitted on the original dot branch. No push, publish,
deployment, GitHub comment, or external account switch was performed. The
pre-existing untracked `.claude` file was left untouched. Run `npm ci` and
`npm test` once dependency access is restored before accepting the change.
