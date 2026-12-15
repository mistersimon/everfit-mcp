# everfit-mcp

MCP server + API client for [Everfit](https://everfit.io), from the **client** side (not coach).
Reads your assigned training sessions, workout detail, and profile.

Unofficial. Reverse-engineered from iOS app traffic (v3.88.1); Everfit can change or block these
endpoints at any time.

## Install

Needs Node >= 20. Nothing else — no Python, no build step.

```bash
npx everfit-mcp            # run the MCP server over stdio
npx -p everfit-mcp everfit sessions   # or the CLI
```

Not published yet? Three ways to install it elsewhere without a registry:

```bash
npm pack                                  # produces everfit-mcp-<version>.tgz
npm i -g ./everfit-mcp-0.0.3.tgz          # copy the tarball to any machine
npx github:mistersimon/everfit-mcp        # or install straight from the git repo
git clone https://github.com/mistersimon/everfit-mcp.git && npm install   # for development
```

### Claude Code

```bash
npx -p everfit-mcp everfit login --save-password   # once, prompts for your password
claude mcp add everfit -- npx -y everfit-mcp       # no credentials in the config
```

### Claude Desktop / Cursor / any MCP client

Run `npx -p everfit-mcp everfit login --save-password` once, then in
`claude_desktop_config.json` (or the equivalent):

```json
{
  "mcpServers": {
    "everfit": {
      "command": "npx",
      "args": ["-y", "everfit-mcp"]
    }
  }
}
```

Credentials come from the stored session, so nothing secret goes in this file. Env vars still work
if you prefer them — see [Credentials](#credentials).

### Hosting it elsewhere

What a host needs to run the MCP server: Node >= 20, the ability to spawn a child process and talk
MCP over **stdio**, per-server env vars, and outbound HTTPS to `api-prod4.everfit.io`. No inbound
port, no writable disk. Any agent host meeting that runs it with `npx -y everfit-mcp` and two env
vars, exactly like Claude Code.

Two cases that need more than a config entry:

- **Host only accepts remote (HTTP) MCP servers.** This ships stdio only. The SDK's
  streamable-HTTP transport is a small addition, but an HTTP endpoint holding your Everfit
  credentials needs its own auth — don't expose it unauthenticated.
- **Runtime without Node** (React Native / Hermes, browsers, Cloudflare Workers, Deno).
  `src/server.mjs` and `src/cli.mjs` are Node-only: child process, `node:fs`, stdio. But
  `src/client.mjs` (`everfit-mcp/client`) is dependency-free
  and uses only web-standard globals (`fetch`, `URL`, `URLSearchParams`, `atob`, `Intl`) — no
  `process`, no `Buffer` — so you can import it directly and skip MCP. `npm test` asserts this by
  loading it with `process` and `Buffer` deleted.

## Credentials

Everfit has no API keys, so auth is your app email and password. Two ways to supply them.

### Recommended: `everfit login`

```bash
npx -p everfit-mcp everfit login --save-password
```

Prompts for email and password (password is not echoed) and writes a session to
`~/.config/everfit/session.json`, mode `600`. Then the MCP config needs **no credentials at all**:

```json
{ "mcpServers": { "everfit": { "command": "npx", "args": ["-y", "everfit-mcp"] } } }
```

The first login from a new machine triggers Everfit's two-factor check: Everfit emails you a
6-digit code and `everfit login` asks for it. The session file keeps the device id Everfit now
trusts, so renewals after that need no code (until Everfit's trust expires, roughly six months).

`everfit whoami` shows who is logged in and when the token expires; `everfit logout` deletes the file.

`--save-password` stores the password alongside the token so the session renews itself indefinitely.
Without it only the token is stored, and you re-run `everfit login` when it expires (~10 days).
Either way the secret sits in one `600` file you own rather than in an MCP client config, and it
never passes through the model.

### Or environment variables

Env always wins over the stored session, which is what you want for containers and CI.

| Variable | Purpose |
| --- | --- |
| `EVERFIT_EMAIL`, `EVERFIT_PASSWORD` | Log in on demand, renew forever. Best for containers. |
| `EVERFIT_TOKEN` | Use an existing token, no password anywhere. Get one from `everfit login`. Expires ~10 days after issue and cannot renew itself. |
| `EVERFIT_DEVICE_ID` | Device id Everfit trusts after 2FA. `everfit login` generates and stores one, so you only need this with env-only credentials: run `everfit login` once, copy `deviceId` from the session file, and set it here. Otherwise every fresh process looks like a new device and gets a 2FA challenge it cannot answer. |
| `EVERFIT_TZ` | Timezone header. Defaults to the system timezone. |
| `EVERFIT_API_BASE` | Override the API host if your account is on a different backend shard. |
| `EVERFIT_STATE_DIR` | Where the session file lives. Defaults to `$XDG_CONFIG_HOME/everfit` or `~/.config/everfit`. |

Credentials are never accepted as tool arguments. A token passed per call would sit in the model's
context and in transcripts; keeping auth in the process is the reason there is no `login` **tool**,
only a `login` **command**.

### Statelessness and token expiry

Nothing is written to disk, ever. A token is treated as a *cache of a login*, not as state:

- With email + password the client is effectively stateless. It holds a token in memory for the
  process lifetime, re-logs-in automatically ~5 minutes before the token's `exp`, and also renews
  once on an unexpected `401` (revoked token, changed password, clock skew). Restart the process,
  or run it in a fresh container, and it simply logs in again. Nothing to rotate or refresh by hand.
- With `EVERFIT_TOKEN` alone there is no way to renew, so it stops working ~10 days after issue and
  fails with `token expired and no credentials to renew it`. Fine for a shell session or CI run;
  wrong for a long-lived MCP server install.

The token is a JWT carrying `profileId` (your client id) and `exp`, so the client reads both
locally and needs no extra configuration and no probe request. Everfit's login response does
include a `refresh_token`, but no refresh endpoint appears in the captured traffic — re-login is
the refresh path, which is why the password is the durable credential.

**Whichever you choose, the secret is plaintext at rest.** `everfit login` at least confines it to
one `600` file instead of an MCP config that other tools read, and keeps it out of shell history.
On a shared box, anyone who can read that file has your Everfit account. Never bake credentials
into a container or machine image — pass them at run time. Where you can live with the 10-day
ceiling, `login` without `--save-password` (or a bare `EVERFIT_TOKEN`) limits the blast radius; a
long-lived unattended install needs the password to keep working.

## MCP tools

| Tool | Does |
| --- | --- |
| `list_training_sessions(start_date?, end_date?)` | Workouts in a date range (`YYYY-MM-DD`). Defaults to 7 days back through 14 days ahead, so past *and* upcoming sessions appear. Returns an `assignment_id` per workout. |
| `get_training_session(assignment_id)` | One workout: prescribed sections/exercises/sets plus what you logged. |
| `get_profile()` | Your client profile (name, units, timezone, trainer). |
| `list_activity_types(query?)` | Activity types available to `log_activity` (Run, Walk, Cycling, ...). |
| `log_activity({activity, duration_minutes \| end, start?, distance?, avg_heart_rate?, ...})` | **Writes.** Logs a cardio session your coach can see. Returns the new `activity_id` and an `undo` command. |
| `list_body_metrics()` | Body metrics this account tracks (weight, steps, body_fat, ...) with the units each accepts. Your coach controls the list. |
| `log_body_metric({metric, value, unit?, date?})` | **Writes.** Records a measurement, e.g. `{metric: "weight", value: 82.8}`. Returns the new `entry_id`. No API delete — remove mistakes in the app. |
| `get_macro_day(day?)` | Macro-nutrition day: the goal your coach set, consumed totals, and each logged meal with its `meal_id`. Defaults to today. |
| `get_macro_report(start_date?, end_date?)` | Daily macro totals vs goals over a range. Defaults to the last 7 days. |
| `log_meal({calories, name?, category?, day?, time?, protein?, carbs?, fat?})` | **Writes.** Logs a meal to the macro tracker (the app's quick-add). Returns the new `meal_id` and an `undo` command. |
| `remove_meal(meal_id)` | **Writes.** Deletes a logged meal — the undo for `log_meal`. |
| `list_saved_meals(query?)` | Saved meals — reusable templates created with `save_meal`, each with its nutrition. |
| `log_saved_meal({template_id, servings?, category?, day?, time?})` | **Writes.** Logs a saved template again, scaled by servings. Returns the new `meal_id` and an `undo` command. |
| `save_meal(meal_id)` | **Writes.** Saves a logged meal as a reusable template (the app's "Save meal"). Undo with `unsave_meal`. |
| `unsave_meal(meal_id)` | **Writes.** Removes a meal from the templates. The meal stays logged. |

`log_activity`, `log_body_metric`, `log_meal`, `remove_meal`, `log_saved_meal`, `save_meal` and
`unsave_meal` are the only tools that write. Their descriptions tell the model to confirm details
first and not to invent numbers, but that is a prompt,
not a guarantee — an agent can create real entries in your training log. Nothing an agent does is
permanent: remove a mistaken activity with `everfit delete-activity <id>` and a mistaken meal with
`remove_meal` (both return the exact undo command). Drop the write-tool registrations from
`src/server.mjs` if you want a strictly read-only server.

## CLI

```bash
everfit login [--save-password]        # store a session the MCP server reads
everfit whoami                         # who is logged in, when the token expires
everfit logout                         # delete the stored session
everfit sessions [start] [end]         # workouts, YYYY-MM-DD, default -7d..+14d
everfit days [start] [end]             # raw day-by-day payload, includes rest days
everfit workout <assignment_id>        # one workout, flattened
everfit workout <assignment_id> --raw  # untouched API payload
everfit profile
everfit get <path> [k=v ...]           # any endpoint, e.g. get habits/client-today
```

`get` is the escape hatch for exploring endpoints this package does not wrap yet.

### Logging a cardio session

Cardio and other non-assigned activity is a **log activity**, a different object from a coach's
workout assignment. `everfit log` creates one, the same as "+ Activity" in the app:

```bash
everfit activities                     # popular activity types
everfit activities run                 # search: Run, Trail Run, ...
everfit log Run --duration 46 --distance 7.22km --hr 126
everfit log Run --start "2026-08-12T08:55" --end "2026-08-12T09:41" --distance 4.5mi --dry-run
everfit activity <activity_id>         # read one back
everfit edit <activity_id> --duration 46 --distance 7.22km
everfit edit <activity_id> --no-hr --note "felt easy"   # --no-<metric> clears one
everfit delete-activity <activity_id>  # remove it

everfit metrics                        # body metrics you can log, with their units
everfit weigh 82.8                     # shorthand for: metric weight 82.8
everfit metric weight 82.8 --unit lb --date 2026-09-04
everfit metric steps 9432
```

### Logging meals (macro tracking)

```bash
everfit meal-day                       # today: goal, consumed, meals
everfit meal-day 2026-12-13
everfit meal-report                    # daily totals vs goals, last 7 days
everfit meal-log "Chicken rice" --calories 650 --protein 40 --carbs 70 --fat 22 --category lunch
everfit meal-remove <meal_id>          # undo a log
everfit meal-templates [search]        # saved meals (templates)
everfit meal-save <meal_id>            # save a logged meal as a template
everfit meal-unsave <meal_id>
everfit meal-log-saved <template_id> [--servings 2] [--category lunch] [--day ...]
```

- `--duration` is minutes. With no `--start`, the session is assumed to have just ended.
- Metric flags: `--distance --hr --calories --elevation --cadence --power --reps`. A bare number
  uses the field's default unit (**miles** for distance), so pass `7.22km` if you mean km.
- Each activity type accepts only some metrics. Run takes `distance`, `avg_heart_rate` and `calories`,
  and anything else is rejected with the list it does accept rather than being silently dropped.
- `--dry-run` prints the payload without sending it.
- `metric`/`weigh` take the metric's own unit unless you pass `--unit`; a metric with several units
  and no stored preference asks for one rather than guessing. `--date` accepts `YYYY-MM-DD` (logged
  at local noon) or a full ISO time. There is no delete... Remove a bad entry in the app.
- `edit` merges: the API replaces the whole record, so the client reads the current activity first
  and carries over anything you did not pass. Clear a single metric with `--no-hr`, `--no-distance`
  and so on. `rating` cannot be changed — the API accepts the field and ignores it (verified), so
  the existing value is preserved.

## Library

The package entry point is the MCP server, since that is the primary artifact. The API client is a
subpath import, and needs no MCP:

```js
import { createClient } from "everfit-mcp/client";

const everfit = createClient(); // or { email, password, token, clientId, timezone, baseUrl }
const sessions = await everfit.listTrainingSessions({ start_date: "2026-08-01" });
const detail = await everfit.getTrainingSession(sessions[0].assignment_id);
const habits = await everfit.get("habits/client-today"); // raw GET, any endpoint
```

Also exported from `everfit-mcp/client`: `decodeToken`, `mdy`, `setStr`, `sections`, `statusName`,
`summarizeAssignment`, `EverfitError` (carries `.status`, `.path`, `.body`). Importing
`everfit-mcp` gives you the MCP `server` object and its configured `everfit` client; it only
speaks stdio when run as a script, so importing it is side-effect free.

### Layout

```
src/server.mjs   MCP server (package entry point, `everfit-mcp` bin)
src/client.mjs   Everfit API client, no deps, no Node built-ins
src/store.mjs    session file handling (Node-only, kept out of the client)
src/cli.mjs      `everfit` bin: login/whoami/logout and direct endpoint access
test/index.mjs   npm test
```

## Development

```bash
npm test              # offline: response shaping, token/expiry logic, session store, prompts
node src/cli.mjs login   # run the CLI from a clone without installing
claude mcp add everfit-dev -- node "$PWD/src/server.mjs"   # register the working tree
```

See [HACKING.md](HACKING.md) for information on HTTP endpoint and header discovery,
notes on API quirks, and how to rediscover when Everfit changes the app.

## License

MIT — see [LICENSE](LICENSE).
