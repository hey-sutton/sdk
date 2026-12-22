# manifest.json

**Source:** keep `manifest.json` at the **app project root** (next to `package.json`) —
it is Sutton publish config, not a Vite static asset.

**Publish zip:** required at the **zip root**, sibling of `frontend/` and `backend/`.
`sutton studio pack` (`@heysutton/cli`) stages the root file there. Validated at publish
time. Not uploaded to the serving bucket as-is — Sutton snapshots it onto the publish row
and derives `active.json` / bundle assets from it.

## Schema

```ts
type AppManifest = {
  permissions: string[]; // each entry = appPermissions.key
  backend?: {
    kind: 'cloudflare-worker';
    bindings?: Record<string, 'database' | 'bucket'>; // BINDING_NAME → type
    schedules?: {
      name: string;        // lowercase [a-z0-9-], max 32, unique
      everySeconds: number; // 300–86400
      payload?: unknown;   // ≤4KB JSON, passed to every tick
    }[];                   // max 5; see reference/jobs-and-schedules.md
    webhooks?: {
      path: string;        // lowercase [a-z0-9-], max 32, unique — served at /webhooks/{path}
    }[];                   // max 10; see reference/webhooks.md
  };
  exports?: Record<string, { // functions other apps may call once shared; needs `backend`
    access: 'read' | 'write'; // `write` for anything with a side effect
    description?: string;     // ≤500 chars, shown in Studio's Sharing section
    mcp?: boolean;            // true: also callable by AI assistants on the Sutton MCP
  }>;                         // name ^[a-zA-Z][a-zA-Z0-9_]{0,62}$, max 32; see reference/sharing.md
  build?: {                // written by `sutton studio pack` into the zip copy — do not author it
    starter: string | null; // starter release tag (or git:<sha> from a checkout)
  };
};
```

## Rules

- Deployment channel is platform state, not manifest configuration. Do not add a `preview` or
  `live` flag to the manifest; the same packed artifact can be deployed as a draft and later promoted.
- `permissions` must be an array of known Sutton permission **`key`** strings from MCP
  **`appPermissions`** — never invent strings (see [permissions.md](permissions.md))
- `build` is stamped by `sutton studio pack` so Sutton can tell which starter release a published
  app came from. Never hand-write it — re-pack instead
- If `backend` is present, the zip **must** include `backend/index.js`
- If the zip includes `backend/` files but the manifest has no `backend` block → reject
- `bindings` maps `BINDING_NAME` (`^[A-Z][A-Z0-9_]{0,63}$`) to a type: `"database"` (a
  platform-provisioned D1) or `"bucket"` (a platform-provisioned R2 bucket, read with
  `requireEnv` and used via the standard R2 API — `put`/`get`/`list`/`delete`)
- Binding names must not start with `DIGIT_` — reserved for platform bindings
- At most **one** `database` binding per app for now; at most **10** `bucket` bindings.
  Storage names are platform-derived from the app id + binding name, so keep binding names
  short — very long ones fail the publish — and treat them as permanent: renaming a
  binding points the app at a fresh, empty resource
- Optional `backend/migrations/*.sql` requires a `database` binding. Migrations are additive
  and forward-only — see [d1-migrations.md](d1-migrations.md)
- Optional `backend.schedules` run on the **published app only** (draft cron stays off): name
  `[a-z0-9-]{1,32}` unique, `everySeconds` 300–86400, payload ≤4KB, max 5 — handled via
  `createHandler({ jobs })`; a published deployment replaces the published set wholesale (no
  `schedules` = clears published schedules). See [jobs-and-schedules.md](jobs-and-schedules.md)
- Optional `backend.webhooks` (public inbound POST endpoints, **published app only** — draft Hosts
  404 and do not deliver): `path` `[a-z0-9-]{1,32}` unique, max 10 — handled via
  `createHandler({ webhooks })`; undeclared paths 404 at the platform edge, and the handler
  must verify the provider's signature itself. Draft cron, webhooks, and other
  timer/webhook side effects stay off
- Optional top-level `exports` (requires `backend`): functions other apps in the organization may
  call as the same user, once a publisher of this app shares them in Studio. Names match
  `^[a-zA-Z][a-zA-Z0-9_]{0,62}$`, max 32; each is `{ access: "read" | "write", description?, mcp? }`
  with no other keys, and a description of at most 500 characters. `mcp: true` also offers the
  export to AI assistants on the Sutton MCP, once its handler is wrapped in `mcpExport`. While any
  export of the published version has `mcp: true`, the app's bot can't delete Sutton data (see
  [sharing.md](sharing.md#exports-over-the-sutton-mcp)). Only the published version's
  exports are callable. Implement them with `createHandler({ exports: defineExports({...}) })` —
  see [sharing.md](sharing.md)
- `frontend/index.js` must exist; `frontend/index.html` and `frontend/loader.js` are
  harness-reserved names your bundle may not contain

## Examples

Frontend-only:

```json
{
  "permissions": []
}
```

Sutton API + Worker + D1 + an hourly schedule (permission keys come from `appPermissions` —
`READ_ITEM` / `READ_INVENTORY` here match the full-featured example):

```json
{
  "permissions": ["READ_ITEM", "READ_INVENTORY"],
  "backend": {
    "kind": "cloudflare-worker",
    "bindings": { "STOCK_HELPER_DB": "database" },
    "schedules": [{ "name": "refresh-stock", "everySeconds": 3600 }]
  }
}
```

## Zip layout

Produced by `sutton studio pack`. Upload that zip **unchanged**.

```
manifest.json            # zip root — Sutton publish config
frontend/                # Sutton deploy — required
  index.js               # the entry, by convention
  assets/                # self-hosted Inter (.woff2); served at /app/assets/
backend/                 # Sutton deploy — when manifest.backend is set
  index.js               # single-file Worker ESM, by convention
  migrations/
    0001_init.sql
project/                 # required in the zip — source, SPEC, tooling (not deployed)
  src/
  SPEC.md
  package.json
  package-lock.json      # the app's own, or its share of the workspace's lockfile
```

Max zip size: **10MB**. Do not strip `project/` or rebuild the archive by hand.
