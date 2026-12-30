---
name: ignitify-troubleshooting
description: Diagnose and fix Ignitify failures at the tenant level - a failed or stuck run, a failed build, a refused request (API 401, 402, 403, 413, 429, permission denied, owner key required), a plan limit, a workspace out of credits (pay as you go), a blocked network call, a missing secret, a webhook that does not start a run - with a step-by-step flow, the error catalogue and what to collect before contacting support. Use it whenever an `ignitify` command prints `Error:` or a run is not COMPLETED.
license: Apache-2.0
---

# Troubleshoot

Read `ignitify-getting-started` first. Every diagnostic command below is read-only. Do not run a write to "test a fix" without the user's consent.

## The shape of an error

- Every failure prints an `Error:` line on stderr and exits 1 (130 after Ctrl+C during a wait).
- A failed request prints the server's sentence and its stable code: `Error: secret not found [secret-not-found]`. Read the code in brackets, not the words: the words can change.
- With `--json`, or from an older CLI, the raw body prints: `Error: API 429: {"error":"…","reason":"…","boundBy":"…"}`. Read `reason` and `boundBy` there.
- The next line is `server trace id: <id>`. Keep it for support.
- In the raw body, `boundBy: tier-entitlement` is a plan limit. `boundBy: host-capacity` is a short lack of room on the platform. `boundBy: credit` (a `402`) means the workspace is out of credits (pay as you go).

The full catalogue, line by line: [errors.md](errors.md).

## Diagnosis flow for a run

1. **Get the facts.**
   - `ignitify run:get <run-id> --json`: status, task, deployment, preset, timeout, result or error.
   - `ignitify run:timeline <run-id>`: what happened, and the failure class with one sentence.
2. **Classify.** The failure class in the timeline (or `ignitify run:failures`):
   - `task` → the code or the deployment. Go to step 3.
   - `limit` → "A limit of your plan, or your credits, stopped the run." See `ignitify-limits-and-cost`; check `ignitify quota` and `ignitify notification:list --open`.
   - `cancelled` → someone stopped it. The timeline says who (`via`).
   - `platform` → the platform side. If it repeats, prepare a support report (below).
3. **Read the output.** `ignitify run:logs <run-id> --tail 200`. Find the first error, not the last.
4. **Match a pattern** (table below). Read `task.yaml` and the code before you propose a fix.
5. **Propose one fix**, explain why, and say what the user will see when it works. Validate it offline (`ignitify task:validate <slug>`). Deploy and run again only with the user's consent.

For a build that failed, use `ignitify deployment:get <deployment-id>` and `ignitify deployment:logs <deployment-id>` (see `ignitify-deploy`).

For a task that fails often, start with `ignitify run:failures --days 7` and `ignitify task:get <slug>`.

## Common failure patterns

| You see | Likely cause | Check, then fix |
| :-- | :-- | :-- |
| Run `FAILED`, log ends in a stack trace | A bug in `run()` | Read the trace; fix the code. A thrown error is the run error. |
| Run `FAILED` at once, init message | `init()` threw | The first run after a boot fails with the init error. Fix `init()`. |
| Run `FAILED`, `result exceeds max size` | The result is over the result limit | Return less; write big data to your own storage and return a link. |
| Run `FAILED` after about `timeout_sec` | No sign of life within `timeout_sec` | Raise `run.timeout_sec` (plan cap: `ignitify whoami`) and deploy again, or pass `--timeout-sec` for one run, or use `duration: long` for long work. |
| Run `FAILED`, `Wall-clock cap exceeded` | The run lived past its hard cap: `timeout_sec` × 10 or `timeout_sec` + 1 hour, whichever is less, even while it sends heartbeats | Split the work into shorter runs, or raise `run.timeout_sec` within the plan cap and deploy again. |
| Run `FAILED`, `Declared deadline exceeded` | One try lasted longer than its deadline (`run.deadline_sec`, `--deadline-sec`, or the schedule's own) | Make the work shorter, or raise the deadline (at most 10 times `timeout_sec`) and deploy again. |
| `timeout_sec … is above the run.deadline_sec … of task.yaml` | The run or the schedule asks for more time than the stored deadline | Give a `--deadline-sec` in the range that the message names, or raise `run.deadline_sec` and deploy again. |
| Task error `ECONNRESET` on one host | The host is not in `egress_allow` (a redirect to another host is also blocked) | Add the exact host; check `network.type` is not `none`. |
| Every outbound call fails | `network.type: none` (the default) | Set `type: egress`. |
| Node task error `fetch failed` and nothing more | Node's `fetch` puts the network reason in `err.cause` | Log or rethrow `err.cause.code`. `ECONNRESET`: host not in `egress_allow`. `EAI_AGAIN` or `ENOTFOUND`: the name did not resolve (a typo, or DNS trouble; if it repeats for a correct name, prepare a support report). |
| Run `FAILED`, a declared secret has no value | `secret:set` was never run for that name | Compare `secrets:` with `ignitify secret:list`. The user sets the value. |
| A secret reads as empty or missing in code | The name is not in `secrets:` in `task.yaml` | Declare it; only declared names reach `ctx.secrets`. |
| Go or Rust: every secret reads as empty, and `secrets:` and `secret:list` are right | The task's `ignitify/` client is from CLI 3.10.0 or older | Refresh `ignitify/` (`ignitify-task-authoring`, "Start from the scaffold"), then deploy again with the user's consent. |
| Bidirectional run fails, no public URL | `ctx.ready()` never called, or the task listens on another port | Call `ctx.ready()` after listen; `inbound_port` must equal the port in code. |
| Public URL answers 404 | The path is not in `inbound_routes` | Add a `prefix` or `path`. Prefixes are case-sensitive. |
| Crash or kill with no error of yours | Possibly: memory too small for the work | Try a bigger `run.preset` your plan allows, then deploy again: a run uses the deployed preset. |
| Chunks never reach the caller | `interaction: boundary-only` | Set `interaction: continuous`. |
| Run stays `PENDING`, timeline "Queued: waiting for capacity" | No room right now | `ignitify run:get <run-id>` says why it waits and until when. Wait; or `--on-busy reject` to fail fast. |
| Run in `RETRYING` | A short-lived platform failure | Wait. It counts against limits. Repeats → support. |
| `Error: … [concurrent-run-quota]` | All run slots in use | `ignitify quota`; wait or cancel a run (with consent). |
| `Error: … [task-concurrency-limit]` | The task's own limit (`run.concurrency.limit` in `task.yaml`) is full | Wait or cancel a run (with consent). To change it, edit the file and deploy. |
| `Error: … [run-unit-quota]` | Units full | A lighter preset, or wait. |
| `Error: … [run-rate-quota]` | Too many runs in the window | Wait for the window. |
| `Error: … [rate-limited]` | A script sends too fast | Slow down. |
| `Error: … [credit-exhausted]` or `Error: … [no-credit-yet]` (a `402`) | The workspace pays as it goes and has no credits to run | Stop. Tell the user the workspace is out of credits, and give the Billing link from the error line. Do not retry. Only the owner adds credits; never buy credits or open the billing pages yourself. |
| Run `CANCELLED`, `Stopped: credit ran out` | The credits ran out and the workspace owed too much, so the platform stopped its runs | Tell the user. After the owner adds credits, run it again only with the user's consent. |
| `Run refused — a monthly limit is reached` or `Deploy refused — a monthly limit is reached` | The monthly allowance is used (compute counts run and build seconds) | `ignitify quota` shows the reset time. |
| `Error: API 403 … not included in your current tier` | The plan lacks a capability | `ignitify whoami --full`, the `may_…` lines. |
| `Error: API 401` | The key is wrong, revoked or expired (90 days without use) | The user runs `ignitify login`. |
| `Not signed in.` | No saved key and no `IGNITIFY_API_KEY` | The user runs `ignitify login`. |
| `permission denied: this key needs the <permission> permission` | A user key whose groups lack that permission | Stop. Tell the user the command needs `<permission>`: ask the owner to grant it to your group (`ignitify group:grant <group> <permission>`, owner only). Do not retry, and do not look for another key. |
| `owner key required` | A user key on a `user:*`, `group:*` or `key:*` command | Only the tenant owner manages access. An AI client never runs these commands. |
| `this is the answer to an earlier request with the same --idempotency-key` | A retry of `task:run` with the same key | Not an error: no second run started. The run id is the first one's. |
| `Cannot reach <address> (…)` | Network, DNS or TLS on this machine | Check the network; the reason in brackets names it. |
| `unknown flag --x for <command>` | Typo or wrong command | `ignitify help <command>`. |
| `Refusing to proceed: not a TTY` | A delete in a script | The user runs it in a terminal. Do not add `--yes`. |
| A webhook answers 401, the user's own sender | The signature covers the body alone or other bytes, or the time header is missing or old | Sign `<timestamp>.<delivery-id>.<body>` and send the three headers (see `ignitify-runs`, "Start runs from another system"). |
| A webhook answers 401, a provider such as Stripe or GitHub | `webhook.verify` does not name this provider, or the stored secret is not the one that the provider uses now | `ignitify hook:list <task>` shows the check. Set `verify` in `task.yaml` and deploy with consent, or the user stores the secret of the provider with `secret:set`. |
| A webhook answers 415, a provider | It sends a form, not JSON | Choose `application/json` in the settings of the provider (GitHub: "Content type"). |
| A run of a provider webhook fails because a field is missing | The task reads the event from `payload`, but it is the text in `payload.raw_body` | Parse `payload.raw_body` (see `ignitify-runs`, "Take events straight from a provider"). |
| The receiver refuses every callback | It checks a signature over the body alone | Check `<timestamp>.<delivery-id>.<raw body>` (see `ignitify-runs`, notify). |
| A webhook answers 422 `delivery-id-reused` | The sender used an old delivery id with another body, often because it builds the body again for each retry | Retry with the same body bytes; a new event needs a new id. |
| A webhook answers 429 or 403 `account-limit` | A limit or the credits (429), or the plan or the account (403). The answer does not say which | The owner checks `ignitify notification:list --open`, `ignitify quota`, `ignitify whoami`, and `run.concurrency.limit` in `task.yaml`. A limit that has cleared (runs at the same time, units, run rate, the task's own) leaves no notice. |
| A webhook answers 404 | The hook was deleted | `ignitify hook:list <task>` (the hook belongs to the task, not to a deployment). |
| Timeline "Callback blocked" | The callback URL (`on_finish` or `notify:set`) is not allowed | Use a public HTTPS address the platform can resolve. |
| A webhook answers 503 `hook-secret-unavailable`, or a `hook.refused` notification says its secret is missing, too short, of the wrong form or unreadable | The secret that `webhook` in `task.yaml` names cannot be used | `ignitify hook:list <task>` shows the secret's name. The user stores a value of 32 characters or more with `secret:set`. The address stays, no deploy is needed. If no secret name shows, the webhook was made with `hook:create` and the fault is on the platform side: prepare a support report. |
| Callbacks stopped after a deploy | The callback was set with `notify:set`; it belongs to one deployment and the new one has none | Put it in `task.yaml` as `on_finish` (a task that Terraform deploys needs provider 0.5.3 or later), or the user sets it again on the new deployment (see `ignitify-runs`, notify). |
| `task.yaml declares it` (`managed-by-task-yaml`) on `schedule:update`, `schedule:cancel` or `notify:set` | `task.yaml` declares that schedule or callback | Edit `schedules` or `on_finish` in the file, then deploy with the user's consent. To stop a schedule now: `schedule:pause`. |
| A task runs twice at each slot | The same schedule is in `task.yaml` and was also made by hand | `ignitify schedule:list`: the recurring one with no `name` was made with the CLI, the API or Terraform. Cancel it with the user's consent; if Terraform made it, the user removes it there. |
| A schedule of `task.yaml` does not fire after a deploy | It is paused (a deploy does not resume it), or the deploy reused older code that does not serve | `ignitify schedule:show <sch-id>`, and the warnings of `task:deploy`. See `ignitify-deploy`. |
| A `schedule.missed` notification with reason `deadline-passed` | The platform was late and skipped that slot | Not a task fault. If the slot matters, run it by hand (see `ignitify-runs`). |
| The CLI warns the client is older than the API supports | An old CLI | The user upgrades: `npm install --global ignitify@latest`. |

## Before you contact support

Collect, and never include a key or a secret value:

- `ignitify --version` (both lines), or `ignitify --version --json`;
- the command, the full `Error:` line, and the `server trace id`;
- for a run: `ignitify run:get <run-id> --json` and `ignitify run:timeline <run-id>`;
- for a build: `ignitify deployment:get <deployment-id>`;
- `task.yaml` (it holds no secret values);
- what you expected, and what you tried.

The support report template is [support-report.md](support-report.md). The prompt `prepare-support-report` fills it.

Docs: https://ignitify.dev/docs/guides/troubleshoot and https://ignitify.dev/docs/reference/errors
