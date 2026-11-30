---
title: Updating a Deployed App
order: 6
---
# Updating a Deployed App

This page is for an app that is already deployed with this guide: its repo
holds this pipeline's `.github/workflows/deploy.yml`, and the server serves
it. Updates are listed newest first. Apply each one the app does not have
yet, in order from the oldest missing one.

Never redo the first-deploy steps for an update: server setup, CI keys, the
conf and go-live are done once. The pipeline gained a feature; the app keeps
the setup it already has.

## Extra packages and writable folders (2026-11-30) {#runtime-extras}

**Needed only** if the app calls a system tool the image lacks, or writes to
a folder under `/app`. Otherwise skip this update.

::: agent
Decide from evidence, not by default: the update is needed when the app or a runtime dependency starts a program the image lacks, or writes under `/app`, or the container logs show `spawn <tool> ENOENT` or `EACCES`. Pick the values as described in [Extra packages and writable folders](./prepare-your-app#runtime-extras). Change only the app repo's `Dockerfile`, copying both lines exactly from the new kit's template. Never fix a running server with `docker exec`: the next deploy throws the change away. Test locally before pushing, and leave pushing to staging to the user.
:::

**Update:**

1. Add the two lines below to the `Dockerfile`, with the app's values in
   place of the placeholders: copy them from the new Express kit's
   `Dockerfile`, or re-copy the template and refill it.

   ```dockerfile
   RUN set -f; set -- {{RUNTIME_PACKAGES}}; [ "$#" -eq 0 ] || apk add --no-cache "$@"
   RUN set -f; set -- {{WRITABLE_DIRS}}; for d do case "$d" in /*|.|./*|*/.|*/./*|..|../*|*/..|*/../*) echo "WRITABLE_DIRS: $d must be a folder inside /app, without . or .. parts" >&2; exit 1 ;; esac; mkdir -p "$d" && chown -R node:node "$d" || exit 1; done
   ```

   The first goes right after `WORKDIR /app` in the runtime stage, before
   `COPY package*.json ./`; the second right before `USER node`.
2. Test the image locally:
   [Test the image locally before pushing](./prepare-your-app#test-image-locally).
3. Push to staging.

::: v-pre
`{{RUNTIME_PACKAGES}}` and `{{WRITABLE_DIRS}}` and how to pick them are
covered in
[Extra packages and writable folders](./prepare-your-app#runtime-extras).
:::

A fix made by hand with `docker exec` on the server is lost on the next
deploy: every deploy starts a new container.

## Zero-downtime deploys (2026-11-21) {#zero-downtime}

**Needed only** if users see errors during deploys and you want to remove
the gap. Otherwise skip this update.

**Check**, in the app repo:

::: step level=run where=laptop verify="prints present when the image is ready; no output when it needs the update"
```bash
grep -q 'PM2_KILL_TIMEOUT' Dockerfile && grep -rqE 'SIGINT|SIGTERM' src && echo present
```
:::

`present` means the image is ready. No output means it isn't.

**Update:**

1. Add `ENV PM2_KILL_TIMEOUT=8000` to the `Dockerfile`, after
   `ENV NODE_ENV=production` (or re-copy the `Dockerfile` template from the
   new Express kit).
2. Close the server on `SIGINT` and `SIGTERM`
   ([Is Your App Ready?](./app-readiness), item 13).
3. Test the image locally:
   [Test the image locally before pushing](./prepare-your-app#test-image-locally).
4. Push to staging.
5. Then switch it on: [Zero-Downtime Deploys](../zero-downtime).

## Database migrations (2026-11-17) {#migrations}

**Needed only** when a release has data migrations. An app that never runs
one skips this update.

**Check**, in the app repo:

::: step level=run where=laptop verify="prints present when the app has the update; no output when it needs it"
```bash
test -f .github/workflows/migrate.yml && grep -q 'name: Migration gate' .github/workflows/deploy.yml && echo present
```
:::

`present` means the app has it. No output means it doesn't.

**Update:**

::: v-pre
1. Update the server's `deploy.sh` first:
   [Update the server first](./database-migrations#update-server).
2. Re-copy `templates/node-api/deploy.yml` from the new Express kit and fill
   it with the same values the current workflow uses (app name, image,
   branch names). Copy `templates/node-api/migrate.yml` to
   `.github/workflows/migrate.yml` and fill `{{APP_NAME}}`.
3. Push to staging with `RUN_MIGRATION` unset. The deploy job must stay
   green, with the migration steps skipped.
4. Then follow [Database Migrations](./database-migrations).
:::

## pm2 cluster mode (2026-11-08) {#cluster-mode}

**Needed by every app** whose `Dockerfile` predates cluster mode: the image
starts the app directly (for example `CMD ["node", "dist/server.js"]`) instead
of under `pm2-runtime`.

**Check**, in the app repo:

::: step level=run where=laptop verify="prints present when the app has the update; no output when it needs it"
```bash
grep -q 'pm2-runtime' Dockerfile && echo present
```
:::

`present` means the app has it. No output means it doesn't.

**Update:**

1. Re-copy the `Dockerfile` template, and fill it with `START_SCRIPT` (the
   entry file, e.g. `dist/server.js`, replacing the old start command) and
   `INSTANCES` = `1`.
2. Test the image locally:
   [Test the image locally before pushing](./prepare-your-app#test-image-locally).
3. Push to staging.
4. Check the memory after the first deploy. Read
   [Running more than one worker](./app-readiness#multiple-workers) before
   ever raising `INSTANCES`.
