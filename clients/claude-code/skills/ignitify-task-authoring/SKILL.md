---
name: ignitify-task-authoring
description: Write or change an Ignitify task - the task.yaml file (schema_version, slug, runtime, entry, execution nature, network, secrets, run defaults, run limit, schedules, on_finish, webhook, build with system_packages) and the task code with run(payload, ctx) for the node, python, go and rust runtimes. Use it when the user wants a new task, asks what a task.yaml field means, or a task.yaml check fails.
license: Apache-2.0
---

# Author a task

Read `ignitify-getting-started` first for the safety rules.

## Start from the scaffold

`ignitify task:create <slug> --lang node|python|go|rust --local` writes a task that deploys without edits: `task.yaml`, the entry file, the dependency manifest, the lockfile and a README. `--local` calls no server and needs no key.

- The folder goes under `--dir`, else `$IGNITIFY_TASKS_DIR`, else `./tasks`. The folder name must equal `slug`.
- Go and Rust tasks get the runtime client in an `ignitify/` folder. Do not edit it and do not write it by hand: always scaffold Go and Rust.
- To refresh `ignitify/` in an existing Go or Rust task (for example after a CLI fix), replace the folder with the one from a new local scaffold. Keep the task's own `go.mod`, `go.sum`, `Cargo.toml` and `Cargo.lock`. For a Go task in `tasks/my-task` (use `--lang rust` for a Rust task):
  ```sh
  rm -rf /tmp/ignitify-client
  ignitify task:create client-refresh --lang go --local --dir /tmp/ignitify-client
  rm -rf tasks/my-task/ignitify
  cp -R /tmp/ignitify-client/client-refresh/ignitify tasks/my-task/
  ```
  Then deploy again (ask the user first). A deployed task keeps the client it was built with until you deploy again. Go and Rust tasks that read secrets need the `ignitify/` client from CLI 3.10.1 or later. An older client reads empty secrets, with no error.
- Without `--local`, `task:create` also registers the slug on the server. The slug stays registered: after a delete, `task:create` with it brings the same task back (`revived: true`). Ask the user first.
- Starter `task.yaml` files and small working examples for each runtime: https://github.com/ignitify-dev/ignitify-tenant-harness (folders `templates/task-yaml/` and `examples/`).

## Runtimes

| `runtime` | Entry file (default) | Dependency manifest | Lockfile (required) |
| :-- | :-- | :-- | :-- |
| `node` | `index.ts` | `package.json` | `package-lock.json` |
| `python` | `main.py` | `requirements.txt` | `requirements.txt` (with `--hash` on every line) |
| `go` | `main.go` | `go.mod` | `go.sum` |
| `rust` | `src/main.rs` | `Cargo.toml` | `Cargo.lock` |

An upload without its lockfile is refused. The platform builds the task; you need no toolchain to deploy. Python is 3.11 (Debian bookworm). Python lockfile command (from the scaffold header):
`uv pip compile --universal --generate-hashes --python-version 3.11 requirements.in -o requirements.txt`

## The task code

`run(payload, ctx)` runs once per job. Return a JSON value; it is the run result. `init()` is optional and runs once per process, before the first job.

| Runtime | Shape |
| :-- | :-- |
| node | `export async function run(payload, ctx) { … }` and optional `export async function init() { … }` |
| python | `def run(payload, ctx):` (`async def` works) and optional `def init():` |
| go | `func main() { ignitify.Start(run) }` with `func run(payload json.RawMessage, ctx *ignitify.Ctx) (any, error)`; init: `ignitify.Start(run, ignitify.WithInit(f))` |
| rust | `fn main() { ignitify_runtime::start(|| Ok(()), |payload: Value, ctx| { … }) }` |

The `ctx` object:

| Member (node/python/rust; Go uses capitals) | What it does |
| :-- | :-- |
| `ctx.secrets` | The run's secrets by name. Only names declared in `secrets:` are there. |
| `ctx.chunk(data)` | Sends a progress update before the result. It reaches the caller only with `interaction: continuous`. Only the newest chunk is kept: a fast stream is merged to about one chunk a second (never refused for its speed), and the newest chunk is sent before the result. Read it with `ignitify run:get <run-id> --full`. |
| `ctx.ready()` | Says "my inbound listener is up". Required for `network.type: bidirectional`. |
| `ctx.metric(name, value, type, attrs)` | Records a task metric (`counter` by default). The platform keeps 100 per run. |
| `ctx.callback` | This run's inbound callback (`url` and `verify(rawBody, signature)`), or none. `verify` returns a boolean. |
| `ctx.run` | The run this call serves: `id` (the `run_…` id), `schedule_id` and `scheduled_for` (the slot, UTC ISO 8601). The two schedule fields are empty (null / `None` / `""`) when no recurring schedule started the run, also for `task:run --at`. Go: `ctx.Run.ID`, `.ScheduleID`, `.ScheduledFor`. Go and Rust need the `ignitify/` client from CLI 3.5.0 or later (refresh `ignitify/`, see "Start from the scaffold"). Use `id`, or the pair `schedule_id` + `scheduled_for`, as the idempotency key for writes to other systems. |

Console output goes to `ignitify run:logs`. In Node, print objects with `JSON.stringify`, or they show as `[object Object]`.

## task.yaml

Data only, never executed. File names in order: `task.yaml`, `task.yml`, `task.json`. An unknown key is refused, naming it.

```yaml
schema_version: 1          # required, only 1
slug: my-task              # required, equals the folder name; a-z, 0-9, inner hyphens, 1-63 chars
runtime: node              # required: node | python | go | rust
# entry: index.ts          # optional, default from the table above
secrets: [DB_PASSWORD]     # names only; values come from `ignitify secret:set`
execution: { … }           # the task nature, below
run:
  payload: {}              # default input for task:run
  preset: std.micro        # VM size; stored at deploy, used by every run that names none
  timeout_sec: 120         # silence budget in seconds; stored at deploy, like preset
  deadline_sec: 600        # the most seconds one try of a run may last; stored at deploy
  concurrency: { limit: 3 } # the most active runs of this task at the same time, below
schedules: [ … ]           # recurring runs, below
on_finish: { … }           # a callback when a run ends, below
webhook: { … }             # a URL that starts runs, below
build:
  allowed_hosts: [registry.example.com]  # extra hosts the BUILD may fetch from
  ship: [models/]                        # upload paths copied as they are into the image
  system_packages: [ffmpeg]              # Debian packages the task runs
```

### execution: the task nature

You declare what the task is. The platform derives how to run it. Every field is optional.

| Field | Values (default first) | Effect |
| :-- | :-- | :-- |
| `cardinality` | `one`, `many`, `continuous` | `one`: a new VM per run, torn down after. `many`: warm VM reused between runs. `continuous`: a resident VM. |
| `duration` | `short`, `long` | `long` sends heartbeats so the run can live past `timeout_sec`, up to a wall-clock cap of `timeout_sec` × 10 or `timeout_sec` + 1 hour, whichever is less. `unbounded` is refused: every run has a time limit. |
| `state` | `independent`, `across-runs` | `independent`: each run gets a new task process and an empty scratch drive. `across-runs`: the next run of the same task on a warm VM can get the last run's process, its memory and its scratch files; best-effort, one run after another (warning: no snapshot). Needs `many` or `continuous`. `across-crashes` is refused: a crash or a host reboot loses the VM, so keep durable state in your own storage. |
| `interaction` | `boundary-only`, `continuous` | `continuous` streams `ctx.chunk()` to the caller (the newest chunk, about one a second). |
| `storage_mib` | the preset default | Scratch disk in MiB (`HOME` and the work directory: the place to write files). Wiped at teardown, and emptied after each `independent` run. Less than the default is raised (a note says so). More than the plan limit is refused. |
| `residency` | `auto`, `pinned` | `pinned` keeps the VM until `vm:delete --force` or a delete of its deployment. A host restart loses the pin: `ignitify vm:list --pinned` shows it as lost and the inbox gets a `pin.lost` notice; the next run pins again. Needs `many` or `continuous` and a plan that allows pins. |
| `on_busy` | `queue`, `reject` | What a run of the deployment does when it cannot start at once: wait for room, or fail at once. `task:run --on-busy` overrides it for one run. Not part of the nature. |
| `network` | object, below | |

### execution.network

| Key | Needs `type` | Meaning |
| :-- | :-- | :-- |
| `type` | (required) | `none` (no NIC), `egress` (outbound only), `bidirectional` (outbound and inbound). Default `none`. |
| `egress_allow` | egress, bidirectional | Host allow list, max 32. Omit = any host. `[]` = no host. Only a left-most `*` matching one label (`*.a.com` matches `api.a.com`, not `a.com`). |
| `egress_tls_only` | egress, bidirectional | Drops plain port 80. On by default when `egress_allow` is set. |
| `egress_mbit` | egress, bidirectional | Bandwidth cap. You may only lower the plan ceiling. |
| `inbound_port` | bidirectional (required) | 1024-65535. The task listens here and calls `ctx.ready()`. A change forces a cold boot. |
| `inbound_routes` | bidirectional | Public path allow list: `- prefix: /api/` or `- path: /health`. Omit = no public path. Prefixes are case-sensitive. |
| `inbound_rps`, `inbound_burst` | bidirectional | You may only lower the plan ceilings. |
| `inbound_max_concurrent` | bidirectional | In-flight request cap. A value above the preset ceiling is lowered to it. |

A blocked outbound host shows in the task as a reset connection (`ECONNRESET`), not as a platform error. A bidirectional task runs one VM at a time. Outbound (`egress`) needs a plan that allows outbound; inbound (`bidirectional`) needs a plan that allows both inbound and outbound (`ignitify whoami`). The Free plan allows neither.

### Refused combinations

`task:validate` and `task:deploy` refuse these:
- any network policy key with `type: none`; inbound keys without `bidirectional`; `bidirectional` without `inbound_port`;
- `cardinality: one` with `state: across-runs` or with `residency: pinned`;
- `duration: unbounded`, `state: across-crashes`;
- an unknown `run.preset`, an unknown key anywhere.

### run.preset

Names: `std.micro`, `std.small`, `std.medium`, `std.large`, `std.xlarge`, `mem.large`, `mem.xlarge`, `cpu.large`. Your plan sells only some of them: `ignitify whoami` lists `allowed_presets`. Sizes and limits: `ignitify-limits-and-cost`.

### Schedules, callback, webhook and deadline

The file can say when the task runs and who is told. A deploy applies it, so no extra command is needed. CLI 3.13 and older refuse a file with these keys.

```yaml
run:
  timeout_sec: 300
  deadline_sec: 1800           # at least timeout_sec, at most 10 times it
schedules:
  - name: nightly              # required, unique in the file, same form as a slug
    cron: "0 3 * * *"          # required, 5 fields, quoted
    timezone: Europe/Berlin    # default UTC
    payload: { scope: all }    # default: run.payload, else {}
on_finish:
  url: https://example.com/ignitify   # https only
  secret: CALLBACK_SECRET      # a secret NAME, never the value
webhook:
  secret: HOOK_SECRET          # a secret NAME, never the value
```

| Key | Rule |
| :-- | :-- |
| `schedules[]` | Also takes `overlap` (`skip`, the default, or `allow`), `preset`, `timeout_sec` and `deadline_sec`, with the same meaning as the flags of `schedule:create`. It also takes `execution`: that block **replaces** the whole `execution` of the task for these runs, so write every key again (`network` too), or leave it out. |
| `on_finish` | `url` and `secret` are both required. The platform signs each callback with the secret. |
| `webhook` | A task has one declared webhook. `verify` says who checks each call: leave it out for the user's own sender, or name a provider (`stripe`, `github`, …), `standard-webhooks`, `token` or `task`. `secret` is required, but refused with `task`. The values, `header`, `payload` and what the task gets: `ignitify-runs`, "Take events straight from a provider". CLI 3.17 and older refuse `verify`, `header` and `payload`. |
| `secret` in both | A name. The user stores the value first (32 characters or more), or the deploy is refused. Do not list the name in `secrets:` unless the task code must read it. See `ignitify-secrets`. |
| `run.deadline_sec` | Limits one try of a run, also when the task still sends heartbeats. After a platform retry the clock starts again. A schedule entry, or `task:run --deadline-sec`, can name its own. It never makes a run longer: the wall-clock cap (`duration`, above) still applies, and a `short` task with no sign of life still ends at `timeout_sec`. |

- **Ask before you add, change or remove `schedules`, `webhook` or `on_finish`.** Each schedule slot and each webhook call starts a paid run with no further question; `on_finish` sends each run's id and status to its URL. Show the next fire times first (`ignitify schedule:preview`; it needs `schedules.write`, so with a read-only key give the user the command).
- **The plan must allow them.** `schedules` needs `max_schedules` above 0; `webhook` and `on_finish` need webhooks (`ignitify whoami --full`). Else the whole deploy is refused (403), also the code. `task:validate` and `task:deploy --check` do not see this. The Free plan has neither.
- Never put a secret in a `payload`: the file is in the user's code repository.
- What the deploy does with these keys, and which permissions the key needs: `ignitify-deploy`. How to pause, change or remove a schedule, and how senders sign: `ignitify-runs`.

### run.concurrency: a run limit for the task

`run.concurrency.limit` (1 to 1000) is the most runs of this task that may be active at the same time. No key: only the plan's limits apply. Use it to keep one busy task from taking all run slots, or to protect a database or an API that the task calls. CLI 3.15 and older refuse a file with this key.

- **It counts every active run of the task:** queued, running, and waiting for a platform retry, over all its deployments. With `limit: 1` there is no queue.
- **When it is full:** `task:run` is refused with `task-concurrency-limit`. A webhook call gets 429 `account-limit`, and the event is lost if the sender does not send it again. A schedule waits for a limited time, then the slot is missed (`schedule.missed`).
- **It is not a strict lock.** After a cancel or a timeout, the old VM can live for some seconds beside the next run. A platform retry waits at most 1 hour for room, then starts anyway. If two runs at the same time do harm, use a lock in the user's own database too.
- **A change needs a deploy, but no new build.** A run uses the limit of its own deployment. A lower limit stops no run.
- It cannot raise the plan's limits, and there is no limit per customer or per payload value.

### build.system_packages

Bare Debian (bookworm, main) names: lower case, no version, no path, at most 64 names. Hard dependencies are installed; recommended packages are not. A tool that uses HTTPS also needs `ca-certificates`. A virtual name (`awk`) is refused with the real name to use (`mawk`).

## What the upload takes

- Every file under the task folder, except: `.git`, `.ignitify`, `node_modules`, `__pycache__`, `.venv`, `venv`, `.mypy_cache`, `.pytest_cache` (at any depth), `target` and `dist` (at the root), and `.env` / `.env.*` files (excluded with a warning: use secrets).
- Symlinks and special files are refused. A `.npmrc` or `.yarnrc.yml` with a registry token is refused.
- Files named `*.pem`, `*.key` or `id_rsa*` ARE uploaded and kept in the image, with only a warning. Never keep a real private key in the task folder.
- `.ignitifyignore` at the task root adds more exclusions.
- `ignitify task:pack <slug>` lists the files the next deploy would upload.

## Payload and result size

Both are small and the same on every plan. `ignitify whoami --json` gives the current numbers (`limits.max_payload_bytes`, `limits.max_result_bytes`). A result over the limit fails the run. The body of a webhook call may be larger, up to 64 KiB (`limits.max_webhook_body_bytes`). A JSON payload may have at most 100 nested levels. For more data, write it to your own storage from the task and return a link.

## Check your work

1. `ignitify task:validate <slug>`: offline, no key. Fix every `✗` line.
2. `ignitify task:deploy <slug> --check`: every local check of a deploy, nothing uploaded.
3. Then follow `ignitify-deploy`.

## Common mistakes

- `slug` not equal to the folder name.
- No lockfile, or a Python `requirements.txt` without hashes.
- `egress_allow` set while `type` is still `none`.
- A secret value written in `task.yaml` or in code. Only names go in `secrets:`.
- A large file as payload. Pass a link.
- `ctx.chunk()` with `interaction: boundary-only`: the chunks never reach the caller.
- A secret value in `on_finish.secret` or `webhook.secret`. Both take the NAME of a stored secret.
- A task with `webhook.verify` that reads the event from `payload`. The event is the text in `payload.raw_body`: parse it first.
- A bidirectional task that never calls `ctx.ready()`: the run fails.

Docs: https://ignitify.dev/docs/reference/task-yaml
