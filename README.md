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

`log_activity` and `log_body_metric` are the only tools that write. Its description tells the model to confirm details
first and not to invent metrics, but that is a prompt, not a guarantee — an agent can create real
entries in your training log. There is deliberately **no delete tool**, so nothing an agent does is
destructive; remove a mistaken entry yourself with `everfit delete-activity <id>` (the tool returns
the exact command). Drop the `log_activity` registration from `src/server.mjs` if you want a
strictly read-only server.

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

- `--duration` is minutes. With no `--start`, the session is assumed to have just ended.
- Metric flags: `--distance --hr --calories --elevation --cadence --power --reps`. A bare number
  uses the field's default unit (**miles** for distance), so pass `7.22km` if you mean km.
- Each activity type accepts only some metrics — Run takes distance, avg_heart_rate and calories,
  and anything else is rejected with the list it does accept rather than being silently dropped.
- `--dry-run` prints the payload without sending it.
- `metric`/`weigh` take the metric's own unit unless you pass `--unit`; a metric with several units
  and no stored preference asks for one rather than guessing. `--date` accepts `YYYY-MM-DD` (logged
  at local noon) or a full ISO time. There is no delete — remove a bad entry in the app.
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

## Notes from the captured traffic

- Auth: `POST /api/auth/login/` form-encoded, token goes in the `x-access-token` header (not
  `Authorization`), alongside `x-app-type: ios-client`. A 401 triggers one re-login and retry.
- Dates: the API wants `MM-DD-YYYY`. This client accepts `YYYY-MM-DD` and converts.
- Set values are strings and reps can be ranges (`"4-6"`), so sets render as text:
  `160kg x5 @RPE7 rest120`.
- Assignment `status`: 0 and 2 confirmed (`not_started`, `completed`); 1 (`in_progress`) is
  inferred. Unknown codes pass through as numbers.
- Body metrics are a third object again: `POST /api/body-metric-entry/add-entry` with
  `{client, date, unique_code, value, unit}`. `unique_code` selects the metric ("weight"), `unit`
  is a per-metric ObjectId — there is no global unit table, so both come from
  `GET /api/body-metric/get-full-list-client-body-metric?clientId=`. The server derives `type` and
  the `MM-DD-YYYY` `day` bucket from `date`, so a date-only input is sent at local noon rather than
  midnight. No delete endpoint appears in the captured traffic; entries have to be removed in the
  app. The catalog returns every metric the workspace defines (36 on the captured account,
  including coach-added ones keyed `<name>_<teamId>`), which is a superset of what the app shows.
- Logged activities (cardio) are a separate object from workout assignments:
  `POST /api/log-activities` with `{log_activity_library, tracking_fields, start_time, end_time,
  icon, background_icon_color}`. Duration is implied by the timestamps — there is no duration field.
  `tracking_fields` entries are `{log_activity_field, unit, value}` id triples, and the valid field
  and unit ids for an activity come from `GET /api/log-activity-libraries/:id`.
- Future workouts are ordinary assignments: same endpoint, `status: not_started`, full prescribed
  sets, empty `logged`. There is no separate "upcoming" endpoint and no server-side cap on how far
  ahead you can query — you only get days your coach has actually scheduled, so a range past the
  end of the assigned program returns an empty list rather than an error.
- `get_profile` strips the `firebase_token` the endpoint returns, so credentials stay out of
  model context.

## Development

```bash
npm test              # offline: response shaping, token/expiry logic, session store, prompts
node src/cli.mjs login   # run the CLI from a clone without installing
claude mcp add everfit-dev -- node "$PWD/src/server.mjs"   # register the working tree
```

### Capturing the iOS app's traffic

How the endpoints and headers here were found, and what to redo when Everfit changes something
(for example, login starts returning `400 Please update the app to the latest version`).

On the Mac:

```bash
ipconfig getifaddr en0   # the Mac's LAN IP, needed on the phone
mitmweb --listen-port 8080 -w everfit.flows --set confdir=~/.mitmproxy
```

The web UI opens at <http://127.0.0.1:8081>. If macOS asks whether to accept incoming connections
for Python/mitmweb, allow it.

On the iPhone (same Wi-Fi as the Mac):

1. **Settings → Wi-Fi → (i) on your network → Configure Proxy → Manual**: server = the Mac's IP,
   port `8080`.
2. Open **Safari** (not another browser) at <http://mitm.it> and download the iOS certificate. If
   the page says traffic isn't going through mitmproxy, the proxy setting or firewall is wrong.
3. **Settings → General → VPN & Device Management** → the mitmproxy profile → **Install**.
4. **Settings → General → About → Certificate Trust Settings** → turn on full trust for
   mitmproxy. Without this step HTTPS requests fail with certificate errors.
5. Update the Everfit app to the latest version, log out, and log back in so the login request is
   captured. Then do whatever else you want to see (log a weight, a run, etc.).

In mitmweb, filter with `~d everfit.io`, or read the file afterwards:

```bash
mitmdump -nr everfit.flows --flow-detail 3 '~u auth/login'
```

Compare the request headers and body with `doLogin` in `src/client.mjs`.

The iOS app keeps its device id across reinstalls, so a trusted phone never shows the 2FA step.
The 2FA endpoints (`/api/auth/2fa/verify-otp`, `resend-otp`, `ping`) came from the web app's
JavaScript at <https://app.everfit.io> instead.

When done: set the phone's proxy back to **Off** (otherwise it has no internet once mitmweb stops)
and delete the mitmproxy profile under VPN & Device Management.

The flow file contains your plaintext password and a live token. `.gitignore` excludes `*.flows`
and `*.har`; keep it that way, and delete the file once you have what you need.

### Decompiling the Android app

This procedure shows how to find the API of the Android app when you cannot
capture its traffic. The app uses the write endpoints only when you do the
action, so the traffic does not show them.

> WARNING: APK files from unofficial sources can contain malware. Inspect the
  file on a computer. Do not install it on a device that holds your accounts.

1. Download the APK file. With [apkeep](https://github.com/EFForg/apkeep), run:

   ```bash
   apkeep -a com.everfit -d apk-pure -o acknowledge_dangers=true .
   ```

   You can also extract the installed app with an APK-extractor app. The Play
   Store build is an XAPK file. An XAPK file is a ZIP file. It contains the
   base file `com.everfit.apk` (all the code) and config splits.

2. Extract the `classes*.dex` files from the base file. The app code is in
   these files.

3. Find the dex file that contains the feature. Search the dex files for
   strings that look like API paths:

   ```bash
   strings -n 4 classesN.dex | grep -E '^/?[a-z0-9][a-z0-9/_-]{3,60}$' | grep meal
   ```

   This shows the API vocabulary of the app. It also tells you which dex file
   to use in the next step.

4. Decompile that dex file with
   [jadx](https://github.com/skylot/jadx). Do not decompile the full APK
   file. A full run is slow.

   ```bash
   jadx -d outN --no-res dex/classesN.dex
   ```

5. Read the Retrofit interfaces. The `@GET` and `@POST` annotations show the
   endpoints and the parameters. For example, `MacroAPI.java` shows the meal
   endpoints.

6. Read the request models. The `@SerializedName` annotations show the wire
   field names. The request models are in the `domain/model/request` folder.
   They are the authoritative schemas.

7. Read the call sites. The Kotlin constructors show the fields that the app
   sends for each flow. They also show the fields that the app does not send.

8. Test each endpoint against the live API. Use the CLI command
   `everfit get <path>`. The validation errors show the schema. For example,
   you see `child "x" fails` and `must be one of [...]`. An empty-body POST
   fails the validation before it creates data. You can therefore map an
   unknown body one field at a time.

9. Do one create-and-delete round trip before you trust your model. Change
   one field per test. This method found the `input_type`/`source` bug of
   `macro/add-meal`: two bodies differ in one field, but one body creates a
   record without its meal entry.

> NOTICE: On Termux, install jadx with `pkg install jadx openjdk-25`, and run
  it with `env -u LD_PRELOAD`. The default OpenJDK 21 build aborts on Android
  with a ProtoLogNative error...

## License

MIT — see [LICENSE](LICENSE).
