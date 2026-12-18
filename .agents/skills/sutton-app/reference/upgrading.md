# Upgrading an app's SDK

Each note below starts with what to look for in the app. After `npx -y -p @heysutton/cli@latest
sutton upgrade` and `npm install`, go through every note and apply the ones that match, whatever
version the app came from. A note that doesn't match needs nothing.

This skill already describes the current SDK, so new features need no note here: what the rest
of the skill says is what the upgraded app can use.

## `package.json` lists `@digit/lib-*` packages

The app was built before the SDK was renamed. `upgrade` has already renamed the dependencies
and imports (`@digit/lib-common` → `@heysutton/sdk`, `lib-frontend` → `@heysutton/sdk-react`,
`lib-backend` → `@heysutton/sdk-server`, `lib-build` → `@heysutton/cli`) and removed the
vendored copies under `packages/`.

- Every old export still exists, so the app should build as it is. The `Digit*` names are
  deprecated aliases. Rename them when you touch that code (see the next notes).
- The app now uses the current theme, which follows the Sutton design system. Colours,
  spacing and typography can shift: open every screen in the preview and fix anything that
  no longer lines up, following [design-system.md](design-system.md).
- Search for any remaining `@digit/` string (comments, `tsconfig.json`, docs) and update it.

## Imports `DigitThemeProvider`, `useDigitApiQuery`, `useDigitApiMutation` or `DigitResult`

Deprecated aliases. Use `ThemeProvider`, `useApiQuery`, `useApiMutation` and `ApiResult` from
`@heysutton/sdk-react`. They behave the same.

## Imports `digitJobs` or the `DigitJob*` / `DigitSchedule` types

Deprecated aliases. Use `appJobs` and the matching `AppJobs`, `AppJobRun`, `AppJobRunStatus`,
`AppJobKind` and `AppSchedule` types from `@heysutton/sdk-server`.

## Uses `DigitHost`, `DigitProxyClient` or the `DigitHost*` types

Deprecated aliases. Use `AppHost` and `AppProxy` (and `AppHostSettings`,
`AppHostDownloadOptions`, `AppHostPrintOptions`). For `window.DigitHost.download(...)` or
`window.DigitHost.print(...)`, call `AppHost.invoke("download", ...)` or
`AppHost.invoke("print", ...)` instead; see [iframe-constraints.md](iframe-constraints.md).

## A job, schedule or webhook handler calls the Sutton API with a token from env or secrets

From `@heysutton/sdk-server` 1.2.0, every backend handler gets an `api` argument that calls
Sutton as the app's bot. Switch the calls to `api.query(...)`, which takes mutations too
([proxy-and-api.md](proxy-and-api.md#sutton-api-from-the-backend)), then remove the token from
the manifest's env and secrets and tell the user they can revoke it.

## A backend catches errors from `api.query`, or checks for `UPSTREAM_ERROR` or a `502`

A Sutton API call refused for going over a request limit used to throw a `HandlerError` with code
`UPSTREAM_ERROR` and status `502`. It now throws code `RATE_LIMITED` with status `429`, the
limit's message, and `limit` and `retryAfterSeconds` when the response had them. A `fetch` or webhook handler that doesn't catch it now answers `429`
instead of `502`.

- Where the app treats `UPSTREAM_ERROR` or `502` as "Sutton is down", handle `RATE_LIMITED`
  separately: reduce the requests that action makes, and don't retry in a loop
  ([proxy-and-api.md](proxy-and-api.md#request-limits)).
- Where the frontend reads the backend's error, a `RATE_LIMITED` code with status `429` now
  arrives instead of `UPSTREAM_ERROR`, and `AppErrorAlert` shows the rate-limit guidance.

## Frontend code calls a console method other than `console.warn` or `console.error`

That's `console.log`, `info`, `debug`, `table`, `dir`, `dirxml`, `trace`, `assert`, `clear`,
`count`, `countReset`, `group`, `groupCollapsed`, `groupEnd`, `time`, `timeEnd`, `timeLog`,
`timeStamp`, `profile` and `profileEnd`. `studio pack` used to strip these calls from the frontend
bundle, along with any argument it could drop, so `console.log(cart.items[0].sku)` never ran. The bundle now keeps every console
call and runs its arguments. The preview prints them in the browser's console, and a published
app keeps them quiet: only warnings and errors print there.

- An argument that throws now throws in the app. Look at each call's arguments for reads that can
  fail, such as an index into a list that may be empty, and guard them or remove the call. The
  preview runs the same bundle the published app gets, so check it before publishing.
- Keep logs out of code that runs on every render or for every row: a published app doesn't
  print them, but still evaluates their arguments.

<!--
Maintainers: add a note when a release renames, removes or changes the behaviour of anything an
app can use. Start the heading with what to grep for in the app, not a version number, and keep
old notes: an app can upgrade from any earlier version.
-->
