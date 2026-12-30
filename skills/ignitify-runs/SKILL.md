---
name: ignitify-runs
description: Start and control Ignitify runs - task:run with --payload, --wait, --timeout-sec, --deadline-sec, --on-busy, --deployment, --at and --idempotency-key; run statuses; safe retries with no duplicate run; scheduled runs, one-time (--at) and recurring (schedule:create with a cron expression, schedule:update, schedule:show, schedule:pause, schedule:resume, schedule:list, schedule:cancel); webhooks that start runs, also straight from Stripe, GitHub and other providers (webhook.verify, hook:create, signing); end-of-run callbacks (notify:set); schedules, webhook and on_finish declared in task.yaml; run:cancel; starting runs from an application with the TypeScript SDK (@ignitify/sdk); and flows built from runs (chain runs, fan-out, fan-in, branch, loop, one at a time). Use it when the user wants to run a task, pass input, run later, trigger from another system, chain steps into a flow, or stop a run.
license: Apache-2.0
---

# Run a task

Read `ignitify-getting-started` first. A run is a write that uses the plan's limits and costs compute: ask the user before `task:run`.

## Start a run

```sh
ignitify task:run <slug> --wait
ignitify task:run <slug> --payload '{"name":"Ada"}' --wait
```

| Flag | Meaning |
| :-- | :-- |
| `--payload <json>` | Input for this run only. Must be valid JSON and fit the payload limit. Default: `run.payload` from `task.yaml`. |
| `--timeout-sec <n>` | Time limit for this run only. Default: the deployment's `run.timeout_sec`. |
| `--deadline-sec <n>` | The most seconds one try of this run may last, at least its time limit and at most 10 times it. Default: the deployment's `run.deadline_sec`, else none. |
| `--wait` | Follow the run to its end and print the result. Exit code 0 only when the run is `COMPLETED`. |
| `--on-busy queue\|reject` | When the run cannot start at once: `queue` waits for room for a limited time, `reject` fails at once. Default: the deployed `execution.on_busy`, else `queue`. A bidirectional task runs one VM at a time: queued runs run in turn, but behind a busy pinned VM a run is accepted, then fails (`bidirectional-busy`), also with `queue`. The flag sets only `on_busy`; every other setting stays the deployed one (CLI 3.8.0 or later). |
| `--deployment <id>` | Run this deployment, not the newest one. |
| `--at <iso>` | Run later (below). |
| `--idempotency-key <key>` | Start at most one run for this key. A retry with the same key gets the first answer (below). |
| `--dir <base-dir>` | Folder that holds the task folders. |

Without `--deployment`, `task:run` runs the deployment of the last `task:deploy` from this folder. With no local state, it runs the task's newest deploy request (by `admitted_at`). A redeploy that must build again moves `admitted_at`; a reuse of a `READY` deployment does not.

Without `--wait`, `task:run` returns at once with the run id and status `PENDING`. Follow it with `ignitify run:get <run-id>` or `ignitify run:timeline <run-id> --follow`. Ctrl+C stops the wait, not the run. `task.yaml` is never written by these flags.

The run uses the preset, the time limit, the deadline and `execution` that the deployment stored from its `task.yaml`. A local edit of `run.preset`, `run.timeout_sec`, `run.deadline_sec` or `execution` takes effect only after `ignitify task:deploy`. `--deployment <id>` runs an older deployment with that deployment's settings. The local `run.payload` is still the default payload.

The task must be deployed (`READY`). See `ignitify-deploy`.

## Run status

| Status | Final | Meaning |
| :-- | :-- | :-- |
| `PENDING` | no | Waits for a place to start. |
| `PROVISIONING` | no | A VM boots. |
| `RUNNING` | no | The code runs. |
| `RETRYING` | no | A short-lived platform failure; it goes back to `PENDING`. It still counts against limits. |
| `COMPLETED` | yes | The task returned a result. |
| `FAILED` | yes | The task failed, or the platform gave up after the last try. |
| `CANCELLED` | yes | Someone stopped it, or its deployment or task was deleted. |

The platform retries only platform failures. A failure of your code is not retried.

A host reboot or retirement stops the VM: the run goes back to the queue and starts again from the beginning, never from where it stopped. A reboot uses one attempt; on a plan with no retry the run ends `FAILED`, and you start it again. A retirement first lets the run finish, up to the longest timeout any plan sells plus one hour. A routine platform deploy does not touch a running run. For a long run, save finished work in your own storage as you go, so a restarted run can skip it.

## Do not start a run twice

A `task:run` that fails with a network error or a timeout of the CLI call may still have started the run. Retry only with an idempotency key:

```sh
ignitify task:run <slug> --deployment <deployment-id> --idempotency-key <key> --wait
```

- Pass `--idempotency-key` on the **first** try, not only on the retry, and keep every other flag the same. A retry with the same key gets the first answer and starts no second run; the CLI says on stderr: `this is the answer to an earlier request with the same --idempotency-key; no new run was started.`
- Pin `--deployment <id>` (from `ignitify task:deploy` or `ignitify deployment:list`). Without it the run takes the task's newest deploy, and a new deploy between two tries changes the request.
- The key: 8 to 255 characters of `A-Z a-z 0-9 . _ : -`, for example `<slug>-2027-01-15-1` or a UUID. Use a new key for each new run. The same key with a different run (another payload, deployment or run setting) is refused: "Use a new --idempotency-key for a different run."
- A refusal that says an earlier request with this key may still be running: retry with the same key shortly.
- The user agreed to one run. A retry with the same key and the same flags is that same run, not a new one.
- **Never retry a `task:run` that was sent without a key.** First check whether the run exists: `ignitify run:list --task-name <slug> --limit 5`. Ask the user before a new run.

A webhook call has its own rule for a repeated call: see "Start runs from another system" below.

## Run later

```sh
ignitify task:run <slug> --at 2027-01-15T03:00:00Z
ignitify schedule:list
ignitify schedule:cancel <sch-id>
```

- The time must be in the future (ISO 8601; `Z` means UTC). No run exists until it fires.
- `--at` and `--wait` cannot go together.
- A user key needs `schedules.write` for `--at`, for every schedule write and for `schedule:preview` (`schedules.read` to list or show), besides `runs.write` for `--at`; without it the command gets `permission denied`.
- After it fires, the schedule leaves `schedule:list` and the run shows in `run:list`.
- It keeps the deployment chosen at submit (the newest, or `--deployment`). When it fires, it takes that deployment's stored settings with the flags you gave (`--on-busy` too), and every plan check runs again. If the deployment was deleted, the plan no longer allows the settings, or a monthly limit is spent, it never runs, and the inbox gets `schedule.missed` (`ignitify notification:list --kind schedule.missed`).
- `schedule:cancel` asks first. Ask the user before you cancel.
- In the task, a run started with `--at` has `ctx.run.schedule_id` and `ctx.run.scheduled_for` both empty, although `schedule:list` showed a `sch_…` id for it. Its key is `ctx.run.id`.

## Run on a repeating schedule

A recurring schedule comes from one of two places. `ignitify schedule:list` shows a `name` only for one that `task.yaml` declares.

| | In `task.yaml` (`schedules`) | By hand (`schedule:create`) |
| :-- | :-- | :-- |
| Use it when | The schedule belongs to the code. Prefer this for a new one. | It is temporary, or not part of the code. |
| Create, change | Edit the file, then `task:deploy` | `schedule:create`, `schedule:update` |
| Remove | Remove the entry, then `task:deploy` | `schedule:cancel` |
| Pause, resume | `schedule:pause`, `schedule:resume`. A deploy keeps the pause. | The same |

`schedule:update` and `schedule:cancel` refuse a declared schedule (`managed-by-task-yaml`). To stop one now, ask the user, then use `schedule:pause`. **Do not remove the entry to pause it**: an entry that is put back is a new, active schedule. The keys: `ignitify-task-authoring`. What a deploy does with them: `ignitify-deploy`.

```sh
ignitify schedule:preview "0 3 * * *" --tz Europe/Berlin
ignitify schedule:create <slug> --cron "0 3 * * *" --tz Europe/Berlin --payload '{"day":"yesterday"}'
ignitify schedule:show <sch-id>
ignitify schedule:update <sch-id> --cron "30 3 * * *"
ignitify run:list --schedule <sch-id>
ignitify schedule:pause <sch-id>
ignitify schedule:resume <sch-id>
```

- A recurring schedule starts a paid run at every slot, with no further human act. Ask the user before `schedule:create`, `schedule:update`, `schedule:pause` and `schedule:resume`, and show them the next fire times first (`schedule:preview`).
- The expression has 5 fields (minute hour day-of-month month day-of-week), read in the IANA zone of `--tz` (default UTC). Each slot runs the task's newest READY deployment, so a code update needs no new schedule.
- `--overlap skip` (the default) leaves a slot out while the schedule's last run is still active; `--overlap allow` starts it too.
- `schedule:update` changes a schedule in place: only the flags you give change, and it keeps its id, its runs and its status (a paused schedule stays paused). A new `--cron` or `--tz` counts the next slot from now. `--payload` replaces the whole payload. Do not cancel and create a schedule to change it.
- A resumed schedule fires from its next slot. It does not catch up the slots it missed.
- The platform pauses a schedule after too many missed slots in a row, or when the plan no longer allows what it runs. `schedule:show` says why in plain words. Fix the cause, then ask the user before `schedule:resume`. If the plan does not include recurring schedules, the resume is refused: the user changes plan first.
- A slot that a spent monthly limit (compute or egress) stops does not run and does not count toward the pause: the inbox gets `schedule.missed`, and the schedule runs again after the reset (`ignitify quota`).
- The plan limits how many recurring schedules a tenant holds (`whoami`, `max_schedules`). One more is refused with `schedule-quota`.
- Never put a secret in a payload. The task reads secrets through `ctx.secrets`.
- The task reads its slot in `ctx.run`: `schedule_id` (the `sch_…` id) and `scheduled_for` (the slot time, UTC). When the task writes to another system, key the write on `(schedule_id, scheduled_for)` or on `ctx.run.id`, so one slot writes once (see `ignitify-task-authoring`, the `ctx` table).
- A slot that only waited for a run seat the platform held (for example during a host outage) does not count toward the pause.
- When the platform is late past a slot's start deadline, the slot is skipped: a `schedule.missed` notification with the reason `deadline-passed`. It does not run by itself.

**Resume after a platform incident.** Resume only the schedules the incident paused. The user puts the start of the incident (UTC) in the filter, so a schedule paused before it for another cause stays paused. Ask the user first:

```sh
ignitify schedule:list --json | jq -r '.[]
  | select(.kind=="cron" and .status=="auto_paused" and .pause_reason=="consecutive-misses"
           and .updated_at >= "2027-01-15T01:00:00Z")
  | .schedule_id' | xargs -n1 ignitify schedule:resume
```

**Run a past slot by hand** (to test a schedule, or to run a missed day again). The task reads the slot as `payload.slot ?? ctx.run.scheduled_for`, because a run you start has no schedule. Get the payload of an earlier run (`ignitify run:list --schedule <sch-id> --limit 1`, then `ignitify run:get <run-id> --full`). `ignitify hook:list <slug>` names the deployment the schedule runs. Then, from the task folder, with the user's consent:

```sh
ignitify task:run <slug> --deployment <deployment-id> \
  --payload '{"slot":"2027-01-15T02:00:00.000Z"}' \
  --idempotency-key <sch-id>-2027-01-15T02-00Z --wait
```

The run uses the preset, the time limit, the deadline and `execution` that the deployment stored from its `task.yaml`, as a slot does. A slot also uses the run settings of the schedule (`run_settings` in `ignitify schedule:show <sch-id> --json`). If the schedule sets a time limit or a deadline, pass the same `--timeout-sec` and `--deadline-sec`.

## Start runs from another system (webhooks)

There are two ways to make a webhook:

- **In `task.yaml` (preferred).** The user stores a signing secret, and the file names it: `webhook: { secret: HOOK_SECRET }`. The deploy creates the webhook, and no secret is printed. A new value with `secret:set` works at once and the address stays. Only this way can take events straight from a provider such as Stripe or GitHub (below).
- **By hand.** The user runs `hook:create`. Do not run it yourself: its reply shows a signing secret once, and that secret must not go into your context.

A task that has both has two addresses, and both work. Move the senders, then the user deletes the old one.

```sh
ignitify hook:create <slug>   # the user runs this
ignitify hook:list <slug>     # safe to run: the address, how calls are checked, the secret's name when task.yaml declares it, the deployment it runs now
```

### Take events from the user's own sender

This is the default check: `verify` is not in the file. The sender sends three headers with each call, and `content-type: application/json`. The body becomes the run payload.

| Header | Value |
| :-- | :-- |
| `x-ignitify-timestamp` | The time in Unix seconds. Required, and within 300 seconds of the server clock. |
| `x-ignitify-delivery` | An id for the call: 1 to 200 visible ASCII characters, no `.` and no spaces. Optional. |
| `x-ignitify-signature` | `sha256=` and the hex HMAC-SHA256 of `<timestamp>.<delivery-id>.<body>`, key = the secret. Sign the exact body bytes that you send. |

```sh
T=$(date +%s); ID=order-1042
SIG=$(printf '%s.%s.%s' "$T" "$ID" "$BODY" | openssl dgst -sha256 -hmac "$HOOK_SECRET" -hex | sed 's/^.* //')
curl -X POST "$HOOK_URL" -H "content-type: application/json" -H "x-ignitify-timestamp: $T" \
  -H "x-ignitify-delivery: $ID" -H "x-ignitify-signature: sha256=$SIG" -d "$BODY"
```

- **A signature over the body alone is refused with 401.** Code that signs in that way must change to the three headers.
- **A repeated call.** The same delivery id with the same body gets 202 and the first run. For a retry, send the same body bytes again with the same id (with a new time and a new signature). The same id with another body gets 422 and starts no run, so do not build the body again for each try (for example with a new "sent at" time). Use a new id for each new event. The platform remembers an id for at least 24 hours; after that, the same id can start a second run.
- **With no delivery id**, sign `<timestamp>..<body>` (two dots). Then the same body on the same webhook gets the first run again for at least 24 hours, sometimes longer. If an equal body can be a new event, for example a daily `{}`, send a delivery id.

### Take events straight from a provider

`webhook.verify` in `task.yaml` says who checks each call. The provider calls the address with its own signature; no server of the user stands between. It needs ignitify CLI 3.18.0, and a deploy with `task.yaml`: `hook:create` cannot do it.

| Who sends | `verify` | Also in the file |
| :-- | :-- | :-- |
| Stripe, GitHub, Shopify, Linear, Vercel, Sentry, Cal.com, Calendly | `stripe`, `github`, `shopify`, `linear`, `vercel`, `sentry`, `cal-com`, `calendly` | `secret` |
| A service that signs in the Standard Webhooks format, for example Clerk or Resend | `standard-webhooks` | `secret`: `whsec_` and then base64 |
| A service that puts a plain secret in a header, for example a Telegram bot | `token` | `secret`, and `header`: its name, in lower case |
| Any other service | `task` | No `secret`: the task checks the call itself |

```yaml
webhook:
  verify: github
  secret: GITHUB_WEBHOOK_SECRET   # a secret NAME, never the value
```

**What the task gets.** Not the event itself, but the whole call. Parse the text:

```js
// payload: { received_at: 1798765432, headers: { "x-github-event": "push", … }, raw_body: "{…}" }
const event = JSON.parse(payload.raw_body);
const kind = payload.headers['x-github-event'];   // GitHub, Shopify and Sentry name the event only in a header
```

Header names are in lower case. The signature that the platform checked is not in them. A `task:run` of such a task must send the same shape. With the default check the run gets the JSON body, as before; `payload: raw` in `webhook` gives the shape above there too.

**Set it up.** The user runs the secret commands and works in the settings of the provider.

1. The user stores a secret. When the provider lets the user choose it (GitHub, Cal.com, Telegram), it is the real one. When the provider makes it and shows it later (Stripe), it is a temporary one:
   ```sh
   openssl rand -hex 32 | ignitify secret:set STRIPE_WEBHOOK_SECRET --stdin
   ```
   For `standard-webhooks`, the temporary value is `whsec_` and then `openssl rand -base64 32`.
2. Deploy, with consent. `ignitify hook:list <slug>` shows the address. The user gives it to the provider.
3. The user stores the secret of the provider with `secret:set`. It works at once. A call before that gets 401, and some providers switch a webhook off after repeated failures.

**Take care:**

- **`verify: task` checks nothing.** Anyone who has the address can start a run, and it costs. The task must check the signature first, on `raw_body`, and stop when it is wrong. Compare a signed time with `received_at`, not with the clock of the run. Set `run.concurrency.limit`. Tell the user before you choose it.
- **Make the task safe to run twice.** The platform finds a repeated call for at least 24 hours: by the signed id with `standard-webhooks`, by the body and the kind of event with `github`, `shopify` and `sentry`, and by the body with every other value. A provider that changes the body when it sends again can start a second run.
- **The run stores the event and its headers.** A person who may read the run can read them.
- GitHub: the content type must be `application/json`. It sends a `ping` event at setup, which starts a run, and it does not send a failed call again by itself.
- Stripe: use `stripe`, not `standard-webhooks`, although its secret also starts with `whsec_`.
- Slack and Discord ask for a special answer when the address is saved. The platform cannot give it: they need a small server of the user in front.
- A task has one declared webhook. For two providers, make two tasks.

### Answers to a sender

| Answer | Meaning |
| :-- | :-- |
| 202 (200 for every other `verify`) | A run started, or a repeated call got the first run. The body has `run_id`. |
| 400 | The body is not a JSON object or list, is not UTF-8 text, or has more than 100 nested levels. |
| 401 | Bad signature, a missing or old `x-ignitify-timestamp`, or a delivery id that is not allowed. The answer says which. |
| 404 | Unknown hook (deleted, or a typo in the URL). |
| 413 | Body over 64 KiB. |
| 415 | The body is not JSON, or the content type is not `application/json`. |
| 403 `account-limit` | The plan or the account does not allow this run. A retry does not help: only the owner can change it. |
| 409 | `no-ready-deployment`: send it again when a deploy is `READY`. `deployment-not-bootable`: a retry does not help; the owner fixes `task.yaml` and deploys again. |
| 431 `headers-too-large` | The headers for the run are over 4 KiB together. |
| 422 `delivery-id-reused` | The id belongs to a call with another body. No run started. Use a new id for a new event. |
| 429 `rate-limited` | Too many calls. Wait for the `Retry-After` time. No run started. |
| 429 `account-limit` | A limit is full (the plan's or the task's `run.concurrency.limit`), or there are no credits. No run started. The same call, with the same id, can work later. |
| 503 `admission-busy` | The platform was busy or had no room. No run started. Send the same call again later, after the `Retry-After` time if there is one. Do the same for any other 503, except the one below. |
| 503 `hook-secret-unavailable` | The webhook's own secret cannot be used. The sender did nothing wrong. See `ignitify-troubleshooting`. |

- **The platform does not keep a refused call.** If the sender does not send it again, the event is lost. When there is no `Retry-After`, the sender waits a little longer before each new try.
- **The sender never learns which limit it was,** because it may be a third party. The owner looks at `ignitify notification:list --open` (`hook.refused`, a spent monthly limit, credits) and `ignitify quota`. A limit that clears on its own (runs at the same time, units, run rate, the task's own limit) opens no notice.
- A webhook belongs to the task. Each run it starts uses the task's newest `READY` deployment, so a new deploy keeps the URL and the secret. With no `READY` deployment, a delivery is refused with 409.
- Webhooks need a plan that allows them (`ignitify whoami --full`, the `may_…` lines). Otherwise `hook:create`, and a deploy whose file has `webhook` or `on_finish`, get a 403.
- `hook:delete` removes a webhook. While `task.yaml` still has `webhook`, the next deploy makes a new one with a new address.
- A webhook run uses the preset, the time limit, the deadline and `execution` (with `storage_mib`) that the deployment stored from its `task.yaml`. If a stored time limit or disk is now above the plan's limit, a delivery is refused with 409 `deployment-not-bootable`; a capability the plan no longer has gives 403 `account-limit`. Fix `task.yaml` and deploy again.

## Get a call when a run ends (notify)

**In `task.yaml` (preferred):** `on_finish` with a `url` and the name of a stored secret. Each deploy sets it, so a code change does not lose it. For a task that Terraform deploys, it needs provider 0.5.3 or later (see `ignitify-terraform`). `notify:set` on that deployment is refused (`managed-by-task-yaml`): edit the file and deploy.

**By hand, for one deployment:** the user sets it, because it needs a signing secret on stdin (32 characters or more):

```sh
printf %s "$NOTIFY_SECRET" | ignitify notify:set <deployment-id> --url https://example.com/hook --secret-stdin
ignitify notify:set <deployment-id> --clear
```

The callback is a POST with the same three headers, signed the same way with the secret of `on_finish` or `notify:set`. Its delivery id is `<run_id>:<status>`. Its body is `{"run_id", "status", "deployment_id", "tenant_id"}`, with no result. The receiver reads the result with `ignitify run:get <run_id>`.

- **The receiver checks each callback:** compute the HMAC over `<timestamp>.<delivery-id>.<raw body>`, compare it in constant time, and refuse a time more than 300 seconds from its own clock. It may drop a delivery id that it already took.
- **A callback set with `notify:set` belongs to one deployment.** A `task:deploy` that makes a new deployment starts with no callback, for scheduled and webhook runs alike. The user runs `notify:set` on the new deployment again, with the same URL and secret. `task:deploy` warns on stderr when the deployment before had a callback. Check with `ignitify deployment:get <deployment-id> --json` (`notify_url`). Terraform sets it on each new deployment.

## Stop a run

```sh
ignitify run:cancel <run-id>              # graceful: the task is asked to stop, then killed
ignitify run:cancel <run-id> --grace 30000
ignitify run:cancel <run-id> --force      # kill now; also needed for a run on a pinned VM
```

Ask the user first. `run:delete` deletes the record only and does not stop a live run.

## Start runs from the user's own application

When the user's application must start runs, do not make it call the `ignitify` command. For a TypeScript or JavaScript server, use the SDK `@ignitify/sdk` (Node 22.13 or newer).

```ts
import { Ignitify } from '@ignitify/sdk';

const ignitify = new Ignitify(); // reads IGNITIFY_API_KEY
const run = await ignitify.runs.start(
  { task: 'make-invoice', payload: { order_id: orderId } },
  { idempotencyKey: `make-invoice:${orderId}` }, // from the event, never random
);
```

- `runs.startAndWait` waits for the end. A failed run is a result, not an exception: check `run.status`.
- `verifyCallback` checks the signature and the time of a callback. `signWebhook` signs a webhook call.
- **On a server only,** never in a browser and never inside a task. The owner gives the application its own user key with only the permissions it needs, from its secret store.
- The version is below 1.0.0, so a minor version can change names: pin it.
- An application in another language can use a webhook (above).
- For your own work as an AI client, keep to the `ignitify` CLI. Do not write an SDK script to get past a rule of these skills.

SDK guides: https://ignitify.dev/sdk

## Build flows (chain runs, flow shapes)

A run does one step. Something outside the VM starts the next step. **Never write a task that starts runs, and never put an API key in a task**, also not to read another run.

Chain runs (https://ignitify.dev/docs/flows/chain-runs):

- **The next step in the result.** The task returns `next` (task and payload) or `done`; the caller reads the result and starts that step.
- **Your own orchestrator.** The user's workflow tool, cron job or queue keeps the flow state, starts each step (`task:run`), waits (`--wait`, `run:get`, or a callback to its own receiver) and starts the next.
- **Run B when A ends.** A's callback points at B's webhook URL and is signed with B's webhook secret. In `task.yaml`: B has `webhook`, A has `on_finish` with B's URL (`hook:list`), and both name the same secret. Deploy B first: its address exists only after that. By hand (`hook:create`, `notify:set`) the user sets both. B gets A's `run_id` and `status`, never A's result, on every final status: B stops unless `status` is `COMPLETED`. A callback set by hand must be set again after each deploy of A. A dropped callback starts no B (`callback.failing`). No circles.

Flow shapes (https://ignitify.dev/docs/flows/flow-shapes):

- **Fan-out.** The orchestrator or a script starts one run per part, a key per part. Above the plan's run limit a start gets `API 429`: start a few at a time. To keep room for the user's other tasks, set `run.concurrency.limit` in this task's `task.yaml`.
- **Fan-in.** The orchestrator keeps the run ids, waits until each is final (`run:get`), then combines the results. Large parts go to the user's own database.
- **Branch and loop.** The task returns the branch or "again"; the caller starts it, counts, and stops at a maximum.
- **One at a time.** `run.concurrency.limit: 1` in `task.yaml` (see `ignitify-task-authoring`): a second `task:run` or webhook call is refused, not queued, and a schedule waits for room. It is not a strict lock. Other ways: the orchestrator starts the next run after the last one ended; or a schedule with `--overlap skip`; or a bidirectional task with `on_busy: queue` (runs in turn on one VM and, with `state: across-runs`, share its memory; behind a busy pinned VM a run fails with `bidirectional-busy`).

Practices for every flow:

- A flow id in every payload and result. The platform has no flow view.
- `--idempotency-key <flow-id>:<step>` on every start. A new try after a `FAILED` run is a new run with a new key.
- The platform retries only its own failures: the orchestrator retries a failed step a few times, then stops the flow. Make each step safe to run twice.
- `--deployment <id>` on every step keeps one code version for the whole flow.
- On stop, `run:cancel` the runs the flow started.

## Common mistakes

- A payload with shell quoting errors. Put JSON in single quotes.
- A big payload. Pass a link; the limit is small (see `ignitify-limits-and-cost`).
- Treating a run with no `--wait` as finished. It is `PENDING`.
- `--on-busy queue` does not wait for the plan's run limits or for `run.concurrency.limit`. Those give `API 429` at once.
- A second `task:run` after a timeout of the CLI call with no `--idempotency-key`. Use a key from the first try; without one, check `run:list` first.

Docs: https://ignitify.dev/docs/guides/pass-input-and-read-results
