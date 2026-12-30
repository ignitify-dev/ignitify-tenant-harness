# Ignitify error catalogue (tenant)

Each entry: what you see, what it means, the fix. Words after `Error:` can change between CLI versions; the code in brackets at the end of a failed request (`Error: <sentence> [<reason>]`) is stable. With `--json`, or from an older CLI, the raw body prints (`Error: API <status>: {…}`); its `reason` and `boundBy` fields are the same stable data. The public page is the authority: https://ignitify.dev/docs/reference/errors

## Four gates refuse a request

| Gate | `boundBy` | Fix |
| :-- | :-- | :-- |
| Plan limit | `tier-entitlement` | Wait for the window or the reset, use less, or a bigger plan. |
| Capacity | `host-capacity` | Wait a short time and try again. It never names a plan. |
| Capability | (403, names the capability) | Change what you declare, or the plan. |
| Credit (pay as you go only) | `credit` (402) | Only a credit frees it. The owner adds credits on the Billing page. |

A user key can also be refused by its permissions (403, below: "Access"). That is not a plan limit.

## Plan limits

| `reason` | You see | Meaning and fix |
| :-- | :-- | :-- |
| `monthly-compute-quota` | `✗ Run refused — a monthly limit is reached (monthly-compute-quota).`, or `✗ Deploy refused — …` for a deploy that needs a build | The monthly compute allowance (run and build seconds) is used. A deploy of unchanged content (image reuse) is never refused. `ignitify quota` shows when it resets. While a payment has failed, it resets at the next paid renewal. |
| `monthly-egress-quota` | `✗ Run refused — a monthly limit is reached (monthly-egress-quota).` | The monthly outbound traffic allowance is used. Only a run that can send traffic (`network.type` not `none`) is refused. `ignitify quota` shows when it resets. |
| `task-quota`, `deployment-quota`, `image-store-quota`, `secret-quota`, `webhook-quota`, `schedule-quota`, `api-key-quota` | `Error: <sentence> [<reason>]` | The plan's count limit for that object is reached (`ignitify whoami`, `ignitify quota`). Delete one you no longer need (the user runs deletes), or a bigger plan. Paused schedules count. `deployment-rate-quota`: too many deploys in the window; wait. |
| `concurrent-run-quota` | `Error: <sentence> [concurrent-run-quota]` (raw: `API 429: {… "reason":"concurrent-run-quota" …}`) | All run slots are in use. `limit` = allowed, `observed` = now. `--on-busy queue` does not wait for it. Wait, or cancel a run. |
| `task-concurrency-limit` | `Error: <sentence> [task-concurrency-limit]` (raw: `API 429: … task run limit reached (run.concurrency.limit in task.yaml: 1) …`) | The task's own limit, not the plan's: this many runs of the task are active. `--on-busy queue` does not wait for it. Wait, cancel a run (with consent), or change `run.concurrency.limit` and deploy. |
| `run-unit-quota` | `Error: <sentence> [run-unit-quota]` (raw: `API 429: {… "reason":"run-unit-quota" …}`) | The new run needs more units than are free. Each preset has a weight (`ignitify whoami`). Use a lighter preset or wait. |
| `run-rate-quota` | `Error: <sentence> [run-rate-quota]` (raw: `API 429: {… "reason":"run-rate-quota", "window":"minute" …}`) | Too many runs started in the window. Wait for the window. |
| `rate-limited` | `Error: <sentence> [rate-limited]` (raw: `API 429: {"error":"API request rate limit exceeded", …}`) | Too many API requests per second. Slow the script. `task:deploy` gets it too when the workspace uploads too many deploys at once; it waits and uploads again by itself, at most 3 times. |
| `admission-busy`, `deploy-busy` | `server busy, retrying in 5s` on stderr, then the normal answer; or `Error: <sentence> [admission-busy]` (raw: `API 503: …`) | The platform was busy for a short time, and no run or deploy was recorded. `task:run` and `task:deploy` wait and send it again by themselves, at most 3 times. If the error still shows, wait a minute and try again. |

For a plan limit or the task's own limit, a webhook sender gets a neutral `account-limit` instead of the reason, and no run starts (see "Webhooks and callbacks"). A scheduled run waits and tries again for a limited time only when run slots, units, the run rate, the pinned VM limit or `run.concurrency.limit` stop it. A spent monthly limit does not wait: that slot never runs, and the inbox gets `schedule.missed` ("the monthly compute limit is reached", or egress). A recurring schedule is not paused for it and runs again after the reset.

## Credit (pay as you go)

Only for a workspace that pays as it goes (the `tier` line of `ignitify whoami` reads `Pay as you go`). The answer is `402`. Under `--json` the body has `reason`, `boundBy: credit`, and `limit` and `observed` are `0`: a refusal never shows the credits left. There is no `Retry-After`: no wait frees it, only a credit does. An AI client stops, tells the user, and gives the Billing link from the error line. It never buys credits.

| You see | Meaning and fix |
| :-- | :-- |
| `Error: out of credits — add credits on the Billing page: https://…/web/billing [credit-exhausted]` | The credits are used up. A new run and a deploy that needs a build are refused; a deploy that reuses a built image is not. Runs that are running go on, until the workspace owes more than a small overdraft. The owner adds credits on the Billing page. |
| `Error: no credits yet — add credits on the Billing page: https://…/web/billing [no-credit-yet]` | The workspace pays as it goes and has never had credits. The owner adds credits on the Billing page. |
| Run `CANCELLED`, result `Stopped: credit ran out`; timeline "Stopped: your credits ran out", failure class `limit` | The workspace owed more than a small overdraft, or a payment was taken back, so the platform stopped its running runs. The task got its stop signal first. Add credits, then run it again (with the user's consent). |
| A schedule with `status` `auto_paused` and `pause_reason` `credit-exhausted` | Paused because the credits ran out (the `credit.stopped` alert covers it; no `schedule.paused` is sent). It resumes by itself after the owner adds credits. Do not run `schedule:resume`. Slots missed while it was paused do not run later. |
| A `schedule.missed` notification: "there was no credit to run it" | The slot came while the workspace was out of credits. It does not run later. The schedule is not paused for it. |
| The `credit.empty` or `credit.stopped` alert in `ignitify notification:list --open` | The workspace is out of credits (`credit.stopped`: running runs were stopped too). It closes when the owner adds credits (`credit.added`). |

## Capability and declarations

| You see | Meaning and fix |
| :-- | :-- |
| `Error: API 403: {"error":"webhooks are not included in your current tier (capability 'may_use_webhooks' …)"}` | The plan does not allow it. `ignitify whoami --full` lists the `may_…` lines. |
| `Error: task.yaml: unknown run.preset "…" (valid: …)` | Use a name from the list. |
| A `task.yaml` line naming a field (`task:validate` or `task:deploy`) | A value the platform cannot honour. Fix the named field. Pins and inbound network need a plan that allows them. A value above the plan (`storage_mib`, and the ceilings the docs name) is refused, not lowered; `inbound_max_concurrent` above its ceiling is lowered. |
| `Error: API 400: {"error":"execution.storage_mib=… exceeds the scratch limit (… MiB)"}` | Declare at most the plan's scratch limit (`ignitify whoami`). |
| `Error: … the run settings in task … deployed task.yaml are not allowed: … [deployment-not-bootable]` (409) | The deployment stored a `run.preset`, `run.timeout_sec` or `execution` value that the plan no longer allows (for example after a plan change). Fix `task.yaml` and deploy again. |
| `Error: … was not changed: task.yaml declares it …`, `Error: … was not cancelled: task.yaml declares it …`, or with `--json` the reason `managed-by-task-yaml` (409) | `schedule:update`, `schedule:cancel` or `notify:set` on something that `task.yaml` declares. Edit the file and deploy. `schedule:pause` and `schedule:resume` work. |
| `on_finish.secret: …` or `webhook.secret: …`: the secret is not set, is too short, or cannot be opened (400) | The deploy checks the secret that the file names. The user stores a value of 32 characters or more with `ignitify secret:set <NAME> --stdin`, then deploy again. |
| `on_finish.url: …` (400) | The platform cannot call that address. Use a public `https://` address. |
| `task.yaml schedule '<name>': …` | That entry has a value the platform or the plan refuses (cron, zone, preset, a time limit, `execution`, the payload size). Fix the entry. |
| `recurring schedules are not included in your current tier …` (403) | The plan sells no recurring schedules. Remove `schedules` from the file, or change the plan. |
| `✗ Run refused — this bidirectional deployment already has a live VM.` | A task with inbound traffic runs one VM at a time. `--on-busy queue` waits for it. Behind a busy pinned VM a run is accepted, then fails with `bidirectional-busy`, even with `queue`: run it again when the pinned VM is free. |

## Before the request is sent

| You see | Meaning and fix |
| :-- | :-- |
| `Error: Not signed in. Run 'ignitify login', or set the IGNITIFY_API_KEY environment variable.` | No key. The user runs `ignitify login`. |
| `Error: API 401` | The key is wrong, revoked or expired. The user runs `ignitify login`. |
| `Error: unknown flag --… for <command>. Did you mean …?` | `ignitify help <command>`. |
| `Error: payload is N bytes; the limit is M bytes` | Pass a link, not the data. |
| A payload with more than 100 nested levels is refused | Make the JSON flatter, or pass a link to a file. |
| `Error: --wait cannot be used with --at …` | A scheduled run has no run id yet. Drop `--wait`. |
| `Error: at must be in the future` | Give a future ISO 8601 time. |
| `Cannot reach <address> (<reason>)` | No HTTP answer: the reason names DNS, refused connection, timeout or TLS. Check the network. |
| `The saved key is for <address>, not <address>.` | The saved login belongs to another API address. The user signs in again. |
| `… can be read by other users (mode 0…). Run: chmod 600 …` | The saved key file is too open. The user runs the `chmod`. |

## Access (user keys)

A user key holds only the permissions of its user's groups. `ignitify whoami` shows them in the "This Key" block; `ignitify permission:list` lists them all.

| You see | Meaning and fix |
| :-- | :-- |
| `Error: permission denied: this key needs the <permission> permission. Ask the owner to grant it to one of your groups.` | Reason `permission-denied`. The key is a user key and none of its groups grants `<permission>`. An AI client stops and tells the user which permission the command needs. The owner decides: `ignitify group:grant <group> <permission>`. Do not retry, and do not switch to another key. |
| `Error: owner key required: only owner keys manage users, groups and keys. This is a user key.` | Reason `owner-required`. `user:*`, `group:*` and `key:*` need an owner key (from `ignitify login`). The tenant owner runs them; an AI client never does. |
| `Error: user name "…" is not valid: use 1 to 63 lower case letters, digits and '-', starting with a letter or digit` (or `group name`) | A user or group name breaks the name rule. Checked before anything is sent. |
| `Error: unknown permission "…"` | Not one of the 13 permissions. `ignitify permission:list`. |
| `key:create` exits 1: the server answered without the key (a replay of an earlier request) | The key exists but is not shown again. The owner revokes it (`ignitify key:revoke <key-id>`) and creates another. |

## Deploys and builds

| You see | Meaning and fix |
| :-- | :-- |
| `Error: task_id not found in .ignitify/state.json — run \`ignitify task:create <task-id>\` first` | The folder was made with `--local` and never registered, or `.ignitify/` was removed. The user registers it once: `ignitify task:create <slug> --no-scaffold` (the slug stays registered). |
| No deployment found for the task | `ignitify task:deploy <slug>` (with consent). |
| The latest deploy is still building | Wait until `ignitify deployment:get <id>` shows `READY`, or pass `--deployment <older-id>`. |
| `✗ Build failed` and `Error: deployment … failed to build — the build failed at stage "…"` | `ignitify deployment:get <id>` prints the stage and the log tail. Fix the cause (see `ignitify-deploy`). |
| The latest deploy failed | Nothing new to run. Fix the task, deploy again, or run an older `READY` deployment with `--deployment`. |
| An upload refused for a symlink, a special file, or a registry token in `.npmrc` / `.yarnrc.yml` | Remove the file or the token. |
| A note that `.env` was excluded | Expected: `.env` files are never uploaded. Use secrets. |

## Runs

| You see | Meaning and fix |
| :-- | :-- |
| Run `FAILED` with `result exceeds max size (…)` | The result is over the limit. Return less. |
| A storage note: `storage_mib N is below the <preset> default …` | Not an error. The run uses the preset default. |
| `schedule:cancel` exits 1 with "0 rows" | The schedule already fired or is firing. Look for the run in `ignitify run:list`. |
| `Error: --idempotency-key must be 8 to 255 characters of A-Z a-z 0-9 . _ : -, got: …` | Use a key of that form. Checked before anything is sent. |
| `this is the answer to an earlier request with the same --idempotency-key; no new run was started.` | Not an error. The retry got the first run's answer. |
| A refused keyed run with the hint `Use a new --idempotency-key for a different run.` | The key was used before for a different request (another payload, deployment or flag). A retry must repeat the first request exactly; a new run needs a new key. Pin `--deployment` in a retrying script. |
| A refused keyed run with the hint `If an earlier request with this key is still running, retry with the same key shortly.` | The first request with this key may still be in progress. Wait a moment, then retry with the same key and flags. |

## Scripts

| You see | Meaning and fix |
| :-- | :-- |
| `Error: Refusing to proceed: not a TTY. Re-run with --yes to confirm non-interactively.` | A delete or cancel asks first. An AI client must not add `--yes`; the user runs the command. |

## Webhooks and callbacks

| You see | Meaning and fix |
| :-- | :-- |
| `401 {"error":"invalid signature", …}` | For a provider webhook (`webhook.verify`): the check or the stored secret is not the one of the provider. For the user's own sender: the signature must cover `<timestamp>.<delivery-id>.<body>`, not the body alone, with the exact body bytes and the webhook's own secret. The headers and an example are in `ignitify-runs`, "Start runs from another system". |
| `401 {"error":"missing or stale x-ignitify-timestamp: …"}` | Send `x-ignitify-timestamp` in Unix seconds, within 300 seconds of the server clock. Check the sender's clock. A retry needs a new time and a new signature. |
| `401 {"error":"invalid x-ignitify-delivery: …"}` | Use 1 to 200 visible ASCII characters, with no `.` and no spaces. |
| `415 {"error":"the body must be JSON, …"}` | Send a JSON body with `content-type: application/json`. |
| `400` on a hook call | The body is not a JSON object or list, is not UTF-8 text, or has more than 100 nested levels. Fix the sender. |
| `431` with reason `headers-too-large` | The headers that the run would get are over 4 KiB together. Send fewer headers. |
| `404 {"error":"unknown hook"}` | The hook id is wrong or deleted. |
| `409` on a hook call | The task has no `READY` deployment: deploy it; the hook keeps its URL and secret. Or (reason `deployment-not-bootable`) the deployment stored a run setting the plan no longer allows: fix `task.yaml` and deploy again. With `verify: task` the same reason also means that the deployment that serves now does not declare `verify: task` itself, for example after a rollback: deploy the current file again. |
| `503` with reason `hook-secret-unavailable` | The webhook's own secret cannot be used (missing, too short, of the wrong form or unreadable). Not a signature fault: the sender keeps its code. The user stores a value with `secret:set`; the address stays. If `ignitify hook:list <task>` shows no secret name, the webhook was made with `hook:create` and the fault is on the platform side: prepare a support report. |
| `422` with reason `delivery-id-reused` | The delivery id came before with another body. No run started, and the first run stays. For a retry, send the same body bytes. For a new event, use a new id. |
| `413 {"error":"payload too large"}` | The body is over 64 KiB; it is refused before the signature check. Let the sender send a smaller event, or a link. |
| `429` with reason `rate-limited` | The sender calls too fast. No run started. Wait for the `Retry-After` time. |
| `429 {"error":"the account cannot start a run now","reason":"account-limit"}` | A limit is full (the plan's or the task's own), or there are no credits. It does not say which, because the caller may be a third party. No run started. The same call can work later. The owner checks `ignitify quota`, `run.concurrency.limit` in `task.yaml`, and `ignitify notification:list --open` (for example a `credit.empty` alert). |
| `403` with reason `account-limit` | The plan or the account does not allow this run. A retry does not help. The owner checks `ignitify whoami --full` (the `may_…` lines) and `ignitify notification:list --kind hook.refused`. |
| `503` with reason `admission-busy` | The platform was busy or had no room. No run started. Send the same call again later, after the `Retry-After` time if there is one. |
| `notify url rejected: no-resolution` | The platform cannot resolve the host of the callback URL (`notify:set` or `on_finish`). Use a public host name. |
