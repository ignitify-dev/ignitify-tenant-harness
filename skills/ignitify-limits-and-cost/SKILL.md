---
name: ignitify-limits-and-cost
description: Explain Ignitify plans (tiers), limits, presets and usage - whoami, quota, usage, usage:series and usage:export; run slots, units and preset weights; payload and result size; monthly allowances; pay as you go with credits (the 402 credit refusals, the OK, Low and Out of credits states); what makes a task cost more. Use it when the user asks what the plan allows, why a run was refused for a limit or for credits, which preset to choose, or what they used this month.
license: Apache-2.0
---

# Limits and cost

Read `ignitify-getting-started` first. Every command here is read-only.

**Never quote a number from memory.** Plans change. Read the numbers of this account from the CLI.

## Which command shows what

| Question | Command |
| :-- | :-- |
| Which plan, and what does it allow? | `ignitify whoami --full` (`--json` for scripts) |
| What do I hold right now against the limits? | `ignitify quota` |
| What did I use this month, by axis? | `ignitify usage` (`--period YYYY-MM`, `--axis`, `--runs`, `--vms`) |
| Usage per day? Credits per day? | `ignitify usage:series --days 7` |
| The raw lines for a spreadsheet? | `ignitify usage:export --period YYYY-MM --csv` (or `--json`; name exactly one) |
| Plan or pay as you go? Credits left? Credit notices? | `ignitify whoami` (the `tier` line reads `Pay as you go`; the Credits block), `ignitify notification:list --kind credit.empty` (see "Pay as you go (credits)") |

`whoami --full` shows the plan name and version, then the entitlements: `max_tasks`, `max_running_vms`, `max_units`, `max_pinned_vms`, `max_warm_vms`, `max_secrets`, `max_webhooks`, `max_schedules`, the monthly allowances `max_compute_seconds_month` and `monthly_egress_bytes`, the allowed presets, the scratch ceiling, the `may_…` capability lines, and the payload and result limits (`limits.max_payload_bytes`, `limits.max_result_bytes` and `limits.max_webhook_body_bytes` in `--json`).

`quota` counts what you hold now (`used / max`) and the monthly allowances with their reset time. `usage` is the ledger for a calendar month.

The inbox warns before a monthly allowance runs out: `limit.near` at 80 % of it, and the `limit.reached` alert when it refuses work. Read them with `ignitify notification:list --kind limit.near` (or `--kind limit.reached`). `--open` shows open alerts only, so it never lists `limit.near`.

## Pay as you go (credits)

A workspace pays in one of two ways: a monthly plan, or pay as you go with credits. Never both at the same time.

- **How to tell.** The `tier` line of `ignitify whoami` reads `Pay as you go` and its version, for example `Pay as you go v3`. In `--json`, `tier.name` is `payg` and `policy.prepaid` is `true`.
- **Credits left.** For a workspace with credits, `ignitify whoami` shows a **Credits** block: `state` (`healthy`, `low`, `empty` or `stopped`), `balance` (the credits left) and `owed` (only when the workspace owes credits). Owed counts only unpaid debt, not the work that runs now. When the credits ran out, the block ends with "Add credits on the Billing page of the web app." In `--json` it is the `credit` field (`state`, `balance_credits`, `owed_credits`); it is `null` for a workspace with no credits. The key needs `usage.read`; with no `usage.read` there is no block.
- **Credits per day.** For a workspace with credits, `ignitify usage:series --days 7` also shows the credits used per day (run, build, total) and the newest credit history (day, kind, credits, balance after). `--json` does not change.
- **What uses credits.** A run uses credits for its run time, at the rate of its preset. A build of the task's code uses credits for its build time. The rates and the credit packs are on https://ignitify.dev/pricing. Never quote a rate, a pack or a price from memory.
- **Credits do not expire.** They belong to the workspace. Credits bought before a plan are kept, and are not used while the plan runs. When a plan ends with credits left, the workspace moves to pay as you go.
- **The limits still apply.** Pay as you go has limits like a plan: run slots, presets, `timeout_sec`, and the monthly compute and egress allowances. `ignitify whoami` and `ignitify quota` show them.
- **Three states:** OK, Low and Out of credits. Out of credits has two steps. The `state` of the Credits block is `healthy` (OK), `low`, `empty` (the first step) or `stopped` (the second step).
  - **Low:** work goes on. The inbox gets `credit.low`.
  - **Out of credits, first step:** a new run and a deploy that needs a build are refused with `402` (`[credit-exhausted]`, or `[no-credit-yet]` before the first purchase). A deploy that reuses a built image is not refused. A scheduled slot does not run (`schedule.missed`, "there was no credit to run it"). Runs that are running go on. The inbox gets the `credit.empty` alert.
  - **Out of credits, second step (stopped):** when the workspace owes more than a small overdraft, or after a payment is taken back, running runs are stopped too (`CANCELLED`, "Stopped: credit ran out") and recurring schedules are paused (`pause_reason` `credit-exhausted`). The inbox gets the `credit.stopped` alert. Nothing is deleted.
- **After a purchase** the inbox gets `credit.added`. New runs are accepted again, and the schedules paused for credits resume by themselves. Do not run `schedule:resume` for them.
- **Read the notices:** `ignitify notification:list --kind credit.low` (also `credit.empty`, `credit.stopped`, `credit.added`), or `ignitify notification:list --open` for the open alerts. A billing notice ends with the line `next: add credits or change your plan on the Billing page of the web app`.
- **Only the owner adds credits,** on the Billing page of the web app. The `402` error line prints the link. An AI client never buys credits and never changes billing (rule 9 of `ignitify-getting-started`).

## The limits that refuse work

| Limit | Checked | When hit |
| :-- | :-- | :-- |
| Running VMs (run slots) | at each run | `API 429 concurrent-run-quota` |
| The task's own run limit (`run.concurrency.limit` in `task.yaml`, not a plan limit) | at each run of that task | `API 429 task-concurrency-limit` |
| Units (only some plans) | at each run; a run uses its preset's weight | `API 429 run-unit-quota` |
| Runs per window | at each run | `API 429 run-rate-quota` |
| API requests per second | each request | `API 429 API request rate limit exceeded` |
| Monthly allowances: compute (run and build seconds) and outbound traffic (egress) | at each run, and at each deploy that needs a build (compute only); egress refuses only a run that can send traffic | `Run refused — a monthly limit is reached` (`Deploy refused — …` for a deploy; a deploy that reuses an image is never refused). A scheduled slot is skipped. The period starts at the paid billing period, or monthly from sign-up; `ignitify quota` shows when it resets |
| Presets, max `timeout_sec`, scratch (`storage_mib`) | at deploy and at run | refused, never lowered for you. A stored value the plan no longer allows (after a plan change): `409 deployment-not-bootable` at run; fix `task.yaml` and deploy again |
| Capabilities: outbound network, secrets, `duration: long`, `cardinality: continuous`, `state: across-runs`, pins, inbound network, webhooks, retries | each can be off for a plan; see the `may_…` lines of `ignitify whoami --full` | `API 403` or a refusal at deploy |
| Credits (pay as you go only) | at each run, and at each deploy that needs a build | `402` with `[credit-exhausted]` or `[no-credit-yet]`. No wait frees it; only a purchase of credits does. See "Pay as you go (credits)" |
| Payload and result size (same on every plan) | per run | payload: refused before the run; result: the run fails |
| Body of a webhook call: 64 KiB (same on every plan) | per call | `413`, and no run starts |

Details of each refusal: the `ignitify-troubleshooting` skill.

## Presets

`run.preset` sets vCPU, memory and the default scratch disk. Names: `std.micro`, `std.small`, `std.medium`, `std.large`, `std.xlarge`, `mem.large`, `mem.xlarge`, `cpu.large`. The plan sells only some (`ignitify whoami`). On a plan with units, a bigger preset uses more units while it runs. The sizes are on https://ignitify.dev/docs/concepts/presets-and-limits.

Choose the smallest preset that runs the work. If a run crashes with no error of its own, try the next size. A run uses the preset of the deployed `task.yaml`, so deploy again after you change `run.preset`.

## Usage axes (`ignitify usage`)

| Axis | Unit | What grows it |
| :-- | :-- | :-- |
| `compute` | time | VM time of runs (counted when the VM closes). Not the clock of the monthly compute allowance, which counts run and build seconds. |
| `network` | bytes | Outbound traffic. |
| `network_in` | bytes | Inbound traffic. |
| `disk` | byte-hours | Stored images of deployments. |
| `scratch` | byte-hours | Scratch disk reserved by VMs. |
| `runs` | runs | Runs started. |
| `pin` | time | Time VMs stay pinned. |
| `build` | time | Build time of deployments. |

## What makes a task cost more

- A pinned VM (`residency: pinned`): it holds its slot until the user deletes it. Check `ignitify vm:list --pinned`.
- A warm VM (`cardinality: many`) that stays idle; a resident VM (`continuous`).
- A large `storage_mib`: the disk is reserved in full at boot.
- A preset larger than the work needs.
- A long `timeout_sec` on a task that hangs.
- Many deployments kept: each image is stored. Old deployments can be deleted by the user.
- Retried platform failures count against limits.

Prices and plans: https://ignitify.dev/pricing
