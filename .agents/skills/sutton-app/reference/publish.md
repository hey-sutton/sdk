# Deploy a Sutton app

Requires the org `CUSTOM_APPS` feature flag and `publish:app` permission. If either is
missing, stop — there is no alternate publish path. Sutton MCP is required for the standalone
upload workflow below.

Packing is local; the Sutton platform performs the deployment. There is no local Sutton runtime
draft because Workers, env/secrets, D1, and R2 are injected by the platform. The same
channel-neutral `app.zip` can be deployed to draft and later promoted to the published app.

## Choose the workflow

### Sutton App Builder

The builder's `publishAppZip` tool owns upload, draft deployment, and polling:

```text
npm run pack -w apps/app
publishAppZip({ zipPath: "apps/app/app.zip" })
```

`publishAppZip` always deploys a draft. It waits for the draft deployment to reach a
terminal state and reports failure details. A successful result means **the published app is
unchanged**. The user promotes that exact draft build with the **Publish app** button at the
top of the app's page in Studio. The builder must not publish to the published app or describe the draft as
production.

### Standalone MCP

Standalone agents and scripts use the upload-link flow. Sutton MCP is required for this
workflow.

```text
1. apps                     → find appId
2. generateAppUploadLink    → id, uploadUrl, uploadFields
3. HTTP POST zip to uploadUrl (multipart; NOT via MCP)
4. publishApp               → appId + appUploadLinkId + channel
5. appPublish               → poll until succeeded | failed
```

Call MCP `apps`. Match by `name`. Use the returned `id` as `appId`. If the app does not
exist, stop and ask the user to create it in Sutton.

`publishApp` accepts `channel: "preview" | "live"`. Use `channel: "preview"` when testing
without changing production. If `channel` is omitted, it defaults to `live` for backwards
compatibility with existing callers. Promotion is currently an explicit Sutton web action;
do not assume a draft is published just because its `appPublish` row succeeded.

## Prerequisites

1. The user has **created the app in Sutton** (UI). Deployment never creates apps — there are
   no MCP tools to create, update, or delete apps. If the app does not exist, stop and ask
   the user to create it in Sutton.
2. You know the app `id` — resolve it with MCP `apps`, or use the builder's request context.
   If the app does not exist, stop and ask the user to create it in Sutton.
3. GraphQL operations were checked against `graphql-schema://…`, and
   `manifest.permissions` contains the `key` values returned by `appPermissions`.
4. `app.zip` is ready via `npm run pack` (`sutton studio pack` from `@heysutton/cli`).

## Standalone MCP upload

Call MCP `generateAppUploadLink` and save:

- `id` — both `appUploadLinkId` and the later `appPublishId`
- `uploadUrl`
- `uploadFields` — array of `{ key, value }`

MCP cannot carry binary bodies. POST multipart form-data with every `uploadFields` entry first,
then the zip as the final `file` field. The zip must be no larger than **10MB**. If the upload
cannot be completed, stop; do not call `publishApp` against an empty upload.

```bash
# Pseudocode — expand uploadFields into -F key=value pairs, then -F file=@app.zip
curl -X POST "$UPLOAD_URL" \
  -F "key=...from uploadFields..." \
  -F "Content-Type=...from uploadFields..." \
  # ...all other uploadFields...
  -F "file=@app.zip"
```

Upload **`app.zip` as produced**:

```text
app.zip
├── manifest.json
├── frontend/
│   ├── index.js
│   └── assets/          # self-hosted Inter; served at /app/assets/
├── backend/                  # when manifest.backend is set
│   ├── index.js
│   └── migrations/
└── project/                  # required — source, SPEC, package.json (+ lockfile)
```

Do not modify the zip after packing. Sutton deploys `frontend/` and `backend/`; `project/`
must remain in the published zip so the app can be restored for a later iteration.

## Polling and failures

Call `appPublish` with `appId` and `appPublishId` (the upload-link `id`) until the state is
`succeeded` or `failed`. Intermediate states include `queued`, `validating`,
`deployingBackend`, and `publishingBundle`. During `deployingBackend`, Sutton applies pending
migrations. They must be additive and forward-only — see [d1-migrations.md](d1-migrations.md).

For a draft, a succeeded row means the owner can open the draft environment; it does not
mean the published app changed. For a publish to the published app or a later promotion, the published app changes
only after the platform has completed that deployment.

Publish ships the reviewed build and applies pending migrations on the published app only — it is not a
config promote. **Promote does not wipe published env/secrets.** Draft shares published env and
secrets; Sutton Settings write the published app only. Nothing is copied from draft onto the published app for env
or secrets — draft already shares them, and promote is not a config copy.

Published D1 migrations are **fail-closed** on Time Travel. Sutton captures a D1 Time Travel
bookmark before migrating production; if bookmark capture fails, promotion fails and does
not migrate. Sutton does not auto-restore from that bookmark if a later step fails — traffic on
the published app keeps writing after the bookmark, so a restore would drop those rows. The bookmark
stays on the promote row as an operator recovery aid.

On failure, report the returned `error`, fix the app, repack, and start a fresh upload. Each
upload is single-use.

## Roll back to an earlier version

Rolling back puts an earlier build's code back on the published app. It does not roll back the
database.

1. Ask the user which version to restore and get that build's publish id: the upload-link `id`
   from the upload that shipped it. Only ids you kept from this session's uploads, or that the
   user has from an earlier session's publish result, are known. If neither of you has it, stop
   and tell the user. Do not guess an id. Call `appPublish` with that id to get its
   `downloadUrl`, then GET the zip yourself. `downloadUrl` is null when no zip was kept for that
   build, and then it can't be restored.
2. Before you republish, check the migrations added since that version. If one drops or renames
   a table or column the older code uses (a table rebuild counts, since it drops and renames
   tables), adds a `UNIQUE` index, or rewrites values the older code reads, tell the user the
   rollback will break the app and let them decide. Do this even when they asked to publish
   straight to the published app.
3. Republish that zip unchanged through the upload flow above: `generateAppUploadLink`, upload,
   `publishApp`. Deploy it as a draft (`channel: "preview"`) so the user can check it and
   promote it, unless they ask to publish it straight to the published app.

Migrations only move forward. The earlier zip carries earlier migration files, which are already
recorded as applied, so nothing runs and the published database keeps the newer schema. The
older code then runs against that schema, which is why every migration must be
[additive](d1-migrations.md#additive-only-migrations).

For the next change after a rollback, the restored `project/` no longer has the newer migration
files, but the published database still records them as applied. Keep those newer files in
`src/backend/migrations/` (copy them from the newer build's zip or your source) and number new
migrations after the highest one already applied. Never reuse an applied filename: Sutton skips
it without running the new SQL.

## Zip validation reminders

- `manifest.json` at the zip root and `frontend/index.js`
- When `manifest.backend` is set: `backend/index.js`
- `project/` with source, `SPEC.md` and `package.json` (older apps also carry vendored packages under `project/packages/`)
- `manifest.permissions` are **`key`** values from `appPermissions`

See [draft-and-publish.md](draft-and-publish.md) for channel isolation, migrations,
schedules, webhooks, env/secrets, and side-effect guidance.
