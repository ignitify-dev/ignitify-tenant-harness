---
name: ignitify-secrets
description: Use secrets in an Ignitify task - declare secret names in task.yaml, let the user store values with secret:set --stdin, read them as ctx.secrets in node, python, go or rust, list names with secret:list, and name the signing secret of a webhook or an on_finish callback. Use it when a task needs an API key, token or password, or a run fails because a secret has no value.
license: Apache-2.0
---

# Secrets

Read `ignitify-getting-started` first. You handle secret NAMES. The user handles secret VALUES.

## The three steps

1. **Declare the name** in `task.yaml`. Capital letters, digits and underscores, starting with a letter:
   ```yaml
   secrets: [GITHUB_TOKEN]
   ```
2. **The user stores the value.** Give the user this command and let them run it. Never run it yourself and never ask for the value:
   ```sh
   ignitify secret:set GITHUB_TOKEN --stdin < token.txt
   ```
   A value on the command line is refused. The value can never be read back.
3. **Read it in the task:**

   | Runtime | Read |
   | :-- | :-- |
   | node | `ctx.secrets.GITHUB_TOKEN` |
   | python | `ctx.secrets["GITHUB_TOKEN"]` |
   | go | `ctx.Secrets["GITHUB_TOKEN"]` |
   | rust | `ctx.secrets.get("GITHUB_TOKEN")` |

   The run gets only the names that `task.yaml` declares. A secret is per tenant: every task that declares the name reads the same value.

   Go and Rust read secrets only with the `ignitify/` client from CLI 3.10.1 or later. An older client reads empty secrets, with no error. To refresh it, see `ignitify-task-authoring` ("Start from the scaffold").

## Signing secrets for `webhook` and `on_finish`

`task.yaml` can name a stored secret that signs webhook calls or callbacks (see `ignitify-task-authoring`).

- The user stores it **before** the deploy, with 32 characters or more. The deploy refuses a name with no value or a short one. With `webhook.verify: standard-webhooks` the value must also be `whsec_` and then base64.
- When a provider makes the secret and shows it only after it has the address, the user first stores a temporary value of the right form, deploys, gives the address to the provider, and then stores the real value (see `ignitify-runs`, "Take events straight from a provider").
- The sender and the receiver need the same value, and no command shows a stored value again. The user keeps a copy in their own secret store:
  ```sh
  openssl rand -hex 32 > hook-secret.txt
  ignitify secret:set HOOK_SECRET --stdin < hook-secret.txt
  ```
  The user runs both commands, outside the task folder, and deletes the file after that. Do not read it.
- Do not list the name in `secrets:`, unless the task code must read the value.
- A new value works at once, with no deploy, and the old one stops at once. For a webhook, `ignitify secret:set HOOK_SECRET --stdin --keep-old 24h` also accepts calls signed with the old value for that time, from 1h to 7d, so no call is lost while the sender changes. Runs and callbacks use the new value at once. Never use it when the old value leaked.
- A deleted or too short secret stops the webhook (`503`) and the callbacks. A good value repairs it, and the address stays.

## Check

- `ignitify secret:list` shows the names and update times. It is safe to run.
- A run fails if a declared name has no value. Compare `secrets:` in `task.yaml` with `ignitify secret:list`.
- `ignitify whoami --full` shows `max_secrets` for the plan.

## Rules

- Never write a value in `task.yaml`, in code, in a payload, in a commit, or in a `.env` file in the task folder. `.env` files are not uploaded.
- Never log a secret. `run:logs` keeps console output.
- Rotate a value: the user runs `secret:set` again with the new value.
- Remove: the user runs `ignitify secret:delete <NAME>` (it asks first). Check first that no `task.yaml` names it, also under `webhook` or `on_finish`: the command does not refuse a name in use.
- An integration adds the names it needs to `task.yaml`. The user still sets the values.

Docs: https://ignitify.dev/docs/guides/use-secrets
