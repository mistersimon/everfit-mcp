# Exploring the Everfit API

Guide for HTTP endpoint and header discovery of the EverFit API, API quirks, and
what to redo when Everfit changes something. For example, do this when login
starts to return `400 Please update the app to the latest version`.

## iOS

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

## Android

### Decompiling the Android app

This procedure shows how to find the API of the Android app when you cannot
capture its traffic. The app uses the write endpoints only when you do the
action, so the traffic does not show them.

> WARNING: APK files from unofficial sources can contain malware.
  Inspect the file on a computer. Do not install it on a device that holds your
  accounts.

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

4. Decompile that dex file with [jadx](https://github.com/skylot/jadx). Do not
   decompile the full APK file. A full run is slow.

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

8. Test each endpoint against the live API. Use the CLI command `everfit get
   <path>`. The validation errors show the schema. For example, you see `child
   "x" fails` and `must be one of [...]`. An empty-body POST fails the
   validation before it creates data. You can therefore map an unknown body one
   field at a time.

9. Do one create-and-delete round trip before you trust your model. Change one
   field per test. For example, this method found a `input_type`/`source` bug of
   `macro/add-meal`: two bodies differ in one field, but one body creates a
   record without its meal entry...

> NOTICE: On Termux, install *jadx* with `pkg install jadx openjdk-25`, and run it with
  `env -u LD_PRELOAD`. The default OpenJDK 21 build aborts on Android with a
  `ProtoLogNative` error...

## Notes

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
- Meals (macro quick-add) are `POST /api/macro/add-meal` with only `{day, macro, title,
  logged_time, category_name}`. Do not add `input_type` or `source`: the server then creates the
  record *without* its meal entry — the macros count in the day rollup but no meal is listed and
  nothing will delete it (verified against the live API, 2026-12-13; the app sends neither
  field). A meal's deletable id is `meals[]._id` from `get-macro-day-view`, not the add
  response's `_id` (journal record) or `value` (macro doc id); `POST /api/macro/remove-meal`
  takes `{client, mealId}` and resets the day's rollup. The full macro surface is in
  `docs/openapi.json`.
