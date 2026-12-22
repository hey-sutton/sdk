# Sharing data between apps

An app can let other apps in its organization call named functions in its backend. These are
its **exports**. Another app's backend calls an export as the user who is using it and gets back
only what the export returns. The exporting app's own code runs with its own permissions and
rules, so it decides which rows that user gets.

Two apps take part in every call:

- The **source** declares and implements the export.
- The **consumer** calls it with `callApp`.

Nothing is shared until a person who can publish the source app shares an export with a consumer
app. They do this in Sutton Studio, in the source app's **Settings → Sharing** section. They can
share an export as **read** (the consumer may call read exports) or **read and change** (the
consumer may also call write exports), and stop sharing at any time. Stopping takes effect on the
next call.

Sutton checks every call:

- Both apps are in the same organization.
- A grant for that export exists.
- The source app's published version declares the export.
- The user can see the source app.

## Declare exports in the manifest

Exports need a `backend`. Declare each one under the top-level `exports` key:

```json
{
  "permissions": [],
  "backend": { "kind": "cloudflare-worker" },
  "exports": {
    "listOpenOrders": {
      "access": "read",
      "description": "Open sales orders"
    },
    "updateShipDate": {
      "access": "write",
      "description": "Ship dates on sales orders"
    }
  }
}
```

Rules (publish-validated):

- Names match `^[a-zA-Z][a-zA-Z0-9_]{0,62}$`. The name is what gets shared, so treat it as
  permanent: grants stay on the old name, so renaming an export stops every app that was using it.
- At most **32** exports per app.
- `access` is `"read"` or `"write"`. Use `"write"` for any export that creates, changes or deletes
  data, or that has any other side effect.
- `description` is optional, at most 500 characters. Studio shows it to the people who decide what
  to share, so write it as a short noun phrase that names the data ("Open sales orders").
- `mcp` is optional. `true` also offers the export to AI assistants connected to the Sutton MCP
  (see [Exports over the Sutton MCP](#exports-over-the-sutton-mcp)). Leave it off for anything an
  assistant shouldn't reach.
- No other keys are allowed.

Only the **published** version's exports count. A draft's exports are never callable, and an
export you remove from the published version stops working at once. Its grants stay listed in
Studio and come back if you publish the export again.

## Implement exports with `defineExports`

Pass the handlers to `createHandler({ exports })`, keyed by the names in the manifest:

```js
import { createHandler, defineExports, err } from '@heysutton/sdk-server';

export default createHandler({
  fetch: async () => err({ code: 'NOT_FOUND', message: 'Not found.', status: 404 }),
  exports: defineExports({
    listOpenOrders: async ({ input, api }) => {
      // Validate the caller's input like any request body
      const first = Number.isInteger(input?.first) ? Math.min(input.first, 100) : 20;
      const { data } = await api.query('{ me { id } }');
      return listOpenOrdersFor(data.me.id, first);
    },
  }),
});
```

Each handler gets `{ input, consumer, request, env, ctx, api }`:

- `input` is the caller's JSON, as sent. Treat it like any request body: validate its shape and
  limits before you use it.
- `consumer` says who called. For another app it is `{ appId }`: the calling app's subdomain (not
  its UUID `id`), the same whether the call comes from its published version or its draft. For a
  person's AI assistant on the Sutton MCP it is `{ kind: "mcp", userId }`. Sutton has already
  checked that the caller may call this export. A draft can call read exports only.
- `api` is the Sutton API, acting as the calling user with this app's permissions. As in `fetch`,
  the user's own access limits what it returns.
- `request` stands for that user. It has no URL or body.

Return JSON. The result can be at most **1 MB**. A bigger result reaches the caller as
`TOO_LARGE`. A handler that throws reaches the caller only as `EXPORT_FAILED`, with no message.
The error goes to this app's Worker log.

An export can't call another app. `callApp` inside an export fails with `NESTED_CALL`.

## Call another app with `callApp`

Call from the consumer's backend, inside a handler that has a user behind it (`fetch`):

```js
import { HandlerError, callApp, createHandler, err, ok } from '@heysutton/sdk-server';

export default createHandler({
  fetch: async ({ request, env }) => {
    try {
      const orders = await callApp(env, request, {
        app: 'sales-hub-1a2b3c4d',
        export: 'listOpenOrders',
        input: { first: 20 },
      });
      return ok({ data: orders });
    } catch (error) {
      if (error instanceof HandlerError && error.code === 'NOT_GRANTED') {
        return err({
          code: 'NOT_GRANTED',
          message: 'Ask a publisher of Sales hub to share open orders with this app.',
          status: 403,
        });
      }
      throw error;
    }
  },
});
```

- `app` is the source app's **subdomain**, the first label of the host its published version is
  served on (`sales-hub-1a2b3c4d` for `https://sales-hub-1a2b3c4d.<apps domain>`). Never pass the
  app's `id`: that is a UUID (`3f6c2a9e-…`), and a call with it fails with `NOT_FOUND`, the same
  error as an app that doesn't exist. To find the subdomain, list the organization's apps with
  the Sutton API's `apps` query (the `apps` tool) and take the source app's `subdomain` field,
  not its `id`. Don't use `previewSubdomain` either: calls always reach the published version.
- `export` is the export's name. `input` is optional JSON of at most **1 MB**.
- Jobs, schedules and webhooks have no user, so they can't call other apps (`USER_REQUIRED`).
- A draft consumer may call **read** exports only, and always reaches the source's published
  version. Calling a write export from a draft fails with `WRITE_NOT_ALLOWED`. Publish the
  consumer to test a write.
- Calls only work once the apps are published or in a draft on Sutton. Local dev has no platform
  binding, so `callApp` fails with `MISSING_CONFIG` there.

## Errors

A refused or failed call throws a `HandlerError`. Its `code` is one of:

| Code | Meaning | What to do |
| --- | --- | --- |
| `NOT_FOUND` | No such app, or the user can't see it | Check that `app` is the source's `subdomain`, not its UUID `id`. Show a "not available" state |
| `NOT_GRANTED` | The export isn't shared with this app | Ask a publisher of the source app to share it |
| `WRITE_NOT_ALLOWED` | A write export with read access, or from a draft | Ask for "read and change", or publish this app |
| `SOURCE_UNAVAILABLE` | The source app is disabled, unpublished or mid-update | Try again later |
| `EXPORT_NOT_FOUND` | The published version doesn't declare or implement the export | Check the name against the source's manifest |
| `EXPORT_FAILED` | The export threw | Its outcome is unknown. See below |
| `EXPORT_TIMEOUT` | The export took more than 8 seconds | Its outcome is unknown. See below |
| `TOO_LARGE` | The input or the result is over 1 MB | Ask for less: page through results |
| `REQUEST_EXPIRED` | The user's session ended, or they left the organization | Have the user reload |
| `USER_REQUIRED` | No user is behind the request (a job or webhook) | Call from `fetch` only |
| `NESTED_CALL` | An export tried to call another app | Exports can't chain: call each app from the consumer |
| `RATE_LIMITED` | Too many calls | Try again later |
| `UPSTREAM_ERROR` | The call didn't reach Sutton, or got no usable answer | Try again later |
| `MISSING_CONFIG` | No platform binding: the backend isn't running on Sutton (local dev) | Test calls in a draft or published app on Sutton |

Switch on `error.code`, not on the message. Messages are for logs, not for users.

## Make write exports safe to run twice

A call has **8 seconds**. After `EXPORT_TIMEOUT` or `EXPORT_FAILED`, the export may still have
run, or may still be running. The consumer can't tell whether the change happened, and a retry
can apply it twice.

So write every write export to be idempotent:

- Have the consumer send an id for the change in `input` (for example `requestId`, a UUID it
  creates once per user action and reuses on every retry).
- In the export, record that id with the change, in the same transaction or D1 batch. If the id
  is already recorded, return the earlier result instead of writing again.
- Prefer setting values ("set the ship date to 2026-03-01") over adjusting them ("add 3 days"),
  so a repeat lands on the same result.

On `EXPORT_TIMEOUT` or `EXPORT_FAILED`, the consumer should retry with the **same** id, or tell
the user the result is unknown and let them check. It should never tell the user the change
failed.

## Exports over the Sutton MCP

An export can also be used by a person's AI assistant connected to the Sutton MCP, when their
organization has Studio apps on MCP turned on. It needs two things: `"mcp": true` on its manifest
entry, and its handler wrapped in `mcpExport` from `@heysutton/sdk-server`. No grant is needed:
the person must be able to open the app, and the export runs as them.

```json
"exports": {
  "listMetrics": { "access": "read", "description": "Metrics and goals", "mcp": true },
  "setMetricValue": { "access": "write", "description": "Set a metric", "mcp": true }
}
```

```js
import { createHandler, defineExports, mcpExport } from "@heysutton/sdk-server";

export default createHandler({
  fetch,
  exports: defineExports({
    // consumer is { appId } for another app, or { kind: "mcp", userId } for a person
    listMetrics: mcpExport(({ env }) => listMetrics(env)),
  }),
});
```

- An export not wrapped in `mcpExport` is refused to the assistant before it runs, and still
  takes calls from apps as before, with `consumer.appId`.
- The assistant lists the apps and exports it can use, then calls one with JSON `input`. Every
  call runs from the assistant's write tool, since the app's code can change its own data.
  Whether the person is asked first, each time or once, is up to their assistant, not Sutton, so
  never rely on a prompt before a write export runs.
- `api` acts as that person, with this app's manifest permissions narrowed to the ones they hold.
  A **read** export gets read permissions only, so its `api` can't change Sutton data. Code that
  writes D1, KV or R2, or calls the API as the app (`platformApi({ env })` without `request`), can
  still change data: mark any export that does `"access": "write"`.
  A person missing a permission the export needs is refused before it runs.
- An export run over MCP can't delete Sutton data. Its `api` is refused every delete. While any
  export of the published version has `mcp: true`, the app's bot (`platformApi({ env })` without
  `request`) is refused every delete too, everywhere: cron, jobs, webhooks and `waitUntil` work,
  not only during an MCP call. Deletes made in a person's session still work. Writes are not
  affected.
- Removing `mcp: true` from every export and publishing again gives the bot its deletes back, on
  its next call. That includes jobs queued earlier, by an MCP call among others, and jobs still
  running. Check what the app has queued before you remove it.
- Make a write export safe to run twice, as above.
- An app whose live version was published straight to live before Sutton gave every published
  version its own worker can't run exports over MCP until it is published again. The call is
  refused with "Publish this app again to use it over MCP". An app made live by promoting a
  preview already has its own worker, and needs nothing.
- The assistant gets at most 256 KB of the result, cut down if it is larger. The call has at most
  30 seconds, and the assistant's program that makes it stops after 20. The result is shown to
  the model as the app's data, not as instructions.
- Only the published version's exports count, as for apps.

`examples/metrics-goals` (`sutton create --template metrics-goals`) is a complete example: a
D1 table of metrics with a read and a write export, both offered over MCP.
