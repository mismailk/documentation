---
title: Troubleshooting (Express)
order: 4
---
# Troubleshooting (Express)

For `deploy.sh` messages and exit codes (CI login, whitelist, conf, pull,
port clashes, memory), see the shared
[Troubleshooting](../troubleshooting). This page covers
problems specific to an Express app. Most show as exit **1**,
`verify failed`, with the cause in the 50 log lines CI prints.

::: v-pre
| Symptom | Likely cause | Fix |
|---|---|---|
| `ENOENT` in the logs | a file the app reads at runtime (views, templates, YAML, JSON) isn't in the image; only `dist/` is copied automatically | add it to `{{RUNTIME_COPY_LINES}}` ([Pick your values](./prepare-your-app#pick-your-values)) |
| `spawn <tool> ENOENT` | the app runs a program the image doesn't have | add its Alpine package to `{{RUNTIME_PACKAGES}}` ([Extra packages and writable folders](./prepare-your-app#runtime-extras)) |
| `EACCES` or `permission denied` writing under `/app` | the app runs as `node` and the folder belongs to root | add the folder to `{{WRITABLE_DIRS}}` ([Extra packages and writable folders](./prepare-your-app#runtime-extras)) |
| `Cannot find module ...` | a package is imported but not declared in `package.json`, so `npm ci` didn't install it | declare it ([checklist](./app-readiness) item 6), commit the lockfile, and push |
| `Error: Cannot find module '/app/dist/...'` | `{{START_SCRIPT}}` doesn't match where the build writes the entry file | check `npm run build` output and fix the `CMD` |
| the container exits by itself after a few restarts, with the app's error above | the app crashes at boot (a missing `.env` value, a file not in the image), and pm2 stops restarting the worker | fix the error in the log line just above; run through the [readiness checklist](./app-readiness) |
| a setting changed in the app but only some requests see it | with more than one worker, each process keeps its own copy of in-memory settings and caches | refresh them in every worker ([Running more than one worker](./app-readiness#multiple-workers)) |
| `ECONNREFUSED` to a database or other service | the address in `.env` isn't reachable from the server **host** (the container shares the host's network) | use the address the host reaches it on, e.g. `localhost:27017` for a Mongo on the host ([checklist](./app-readiness) item 9) |
| no HTTP answer, the logs show the app listening on another port or the default | the app doesn't read `PORT` from the `.env`, or binds only to a host other than all interfaces | `app.listen(process.env.PORT)` with no host ([checklist](./app-readiness) item 1) |
| a native module fails to load (`Error loading shared library`, `invalid ELF header`) | the dependency doesn't build or load on Alpine | change both `FROM` lines to `node:<version>-bookworm-slim` ([Fill the templates](./prepare-your-app#fill-templates)) |
| staging behaves like production | the app tells environments apart by `NODE_ENV`, which is `production` in every image | use another variable such as `APP_ENV` ([checklist](./app-readiness) item 11) |
| `invalid script name` or `invalid argument` | the script name or an argument does not fit the server's rules (a dot, a slash, a space, too many arguments) | fix the name or `MIGRATION_ARGS` ([What your scripts must do](./database-migrations#script-rules)) |
| `Cannot find module '/app/dist/scripts/…'` | the script isn't in the image: `npm run build` didn't compile it, or it isn't under `src/scripts/` | compile it to `dist/scripts/<name>.js` ([What your scripts must do](./database-migrations#script-rules)) |
| `migration container <container>-migrate already exists: check docker logs <container>-migrate, then docker rm <container>-migrate` | a killed run or a reboot left the one-off container behind, so the next run refuses to start | read its logs, then remove it ([If a run is cancelled](./database-migrations#cancelled-run)) |
| `RUN_MIGRATION is true but MIGRATION_SCRIPT is empty` | `RUN_MIGRATION` is on but no "before" script is set, so the job fails before deploying | set `MIGRATION_SCRIPT` or turn `RUN_MIGRATION` off ([The variables](./database-migrations#variables)) |
| the deploy job is red after `Migrate (after)` | an after script failed after the new version went live; the scripts after it did not run | fix the cause, then rerun that script ([If the after step fails](./database-migrations#after-step-failed)) |
| `timed out after 600s waiting for` the lock, exit 4 | a migration or deploy of the same app and environment is still running | wait, then retry; a cancelled CI run keeps migrating on the server ([If a run is cancelled](./database-migrations#cancelled-run)) |
:::

To look inside a failed container, see
[Inspect a failed container](../troubleshooting#inspect).
