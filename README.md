# Aegis for FiveM

A Lua OneSync anticheat for Standalone, QBCore, ESX, and Qbox servers. The in-game React dashboard ships as prebuilt Vite assets in `web/dist`; all FiveM game scripts and settings use Lua. Aegis does not use reputation scores, automatic bans, or an external backend.

Current catalog reference: FiveM content build **3889**, The Kortz Center Heist. See the [changelog](CHANGELOG.md) for rule changes, sources, and upgrade steps. Aegis does not change your server's content build.

## Install

1. Copy `aegis_fivem` into your FXServer `resources` directory. Use a current FXServer artifact with OneSync. The resource doesn't need Node.js or `npm install` in production.
2. Copy the contents of `server.cfg.example` into `server.cfg`. Assign your actual staff principals before `ensure aegis_fivem`. For example, replace `<rockstar-license-hex>` in `add_principal identifier.license:<rockstar-license-hex> group.aegis.admin` with a staff member's identifier value. Existing ACE groups can be assigned `aegis.view`, `aegis.kick`, `aegis.ban` and optionally `aegis.immune` directly.
3. If using a framework, start it before `ensure aegis_fivem`. Set `Config.Framework` in `config.lua` or leave it on `"auto"`. Check the Aegis startup line for the selected profile, active rule count, and any storage errors. Open `/aegis` from an authorized account.
4. Reviewers can read the dashboard; moderators can also kick; admins can ban and revoke local bans. Staff permissions are always controlled by ACE, regardless of framework. `aegis.immune` protects staff from dashboard moderation, not from detections.

## Configuration

Edit the server-only `config.lua`, then run `restart aegis_fivem`.

- `Config.Framework` accepts `"auto"`, `"standalone"`, `"qbcore"`, `"esx"`, or `"qbox"`. Auto-detection runs at startup. It prefers Qbox if its QBCore bridge is present, and falls back to Standalone if it sees both ESX and a QB-family framework. Select a mode explicitly if you run both.
- `Config.Groups` sets defaults for whole categories. `Config.Rules` lists every individual rule. Set `enabled = true` to turn a rule on, `false` to turn it off, or `"inherit"` to take its group's setting. Set `action = "review"`, `"block"`, or `"inherit"`. Numeric rules also expose `limit` and, for rate checks, `windowMs`. Enabled review-only checks cannot be set to block.
- `Config.Profiles` lets you override groups, individual rules, and trusted teleport resources by framework. Precedence, lowest to highest: base group → profile group → explicit base rule → explicit profile rule. `"inherit"` leaves the prior value unchanged. The shipped profiles share the same review baseline so switching frameworks doesn't unexpectedly change enforcement.
- Configure the dashboard command, ACE names, request limits, incident retention, movement sampling, and moderation limits under their own sections. If you change the ACE names, update `server.cfg` to match.
- `Config.Dashboard.maxRows` sets the page size, not the retention limit. `Config.Movement.batchSize` sets how many players a sweep processes before yielding to the server scheduler (default 32).
- `Config.Groups["kortz-vehicles"]` is off by default. Its 14 individual model rules are available only when FXServer reports content build 3889 or higher. Missing or unrecognized build settings leave those rules unavailable. Existing configs receive missing rule defaults automatically.
- `Config.Damage.targetLookupLimit` bounds server-side entity lookups for the opt-in `damage.cross-bucket` rule. The default is eight, and the maximum is 16. It remains review-only because a target can change routing buckets between the game event and the lookup.

For example, to review police vehicles only on QBCore, add `["vehicle.police"] = { enabled = true, action = "review" }` inside `Config.Profiles.qbcore.rules`. Standalone, ESX, and Qbox keep the base setting for that model. To review a rate check globally, an enabled `explosion.rate` with `limit = 22` and `windowMs = 4000` flags the 23rd and subsequent requests within a rolling four-second window.

### Framework jobs

QBCore 1.3+ (`qb-core`), ESX Legacy (`es_extended`), and Qbox (`qbx_core`) adapters read jobs from server-side exports and show them on the online-player dashboard. No framework is required for Standalone.

For a legitimate job vehicle or weapon, enable `jobExemptions` in the relevant profile and add the exact rule ID to its `rules` table, such as `["vehicle.police"] = { "police", "sheriff" }`. Use job names from your own server. Exemptions apply only to that model rule, never to entity rates or other checks. QBCore and Qbox exemptions require on-duty status by default. ESX defaults to the job name alone because standard ESX job data doesn't require a duty field. If a framework or job lookup is unavailable, no exemption is applied.

## Coverage

| Rules | What they cover |
| --- | --- |
| 22 behavior rules | Network mission entity creation rates, remote damage, explosions, projectile rate, particle effects, remote full-disarm rate, and replicated on-foot movement. |
| 224 vehicle policies | Individual model matches for military, emergency, aircraft, boats, trains, industrial, commercial, special utility, and Kortz Center Heist vehicles. |
| 20 weapon policies | Individual heavy, explosive, and sniper weapon matches in damage or projectile events. |

This is 266 configurable rules, not 266 independent cheat signatures. The shipped configuration enables 48 rules in review mode. Until you opt into blocking, detections neither cancel gameplay events nor punish players.

For add-on content, add an entry like `["vehicle.example_model"] = { group = "emergency", enabled = true, action = "review" }` in `Config.Rules` using your actual model name. Custom weapons use `weapon.<name>` without the `WEAPON_` prefix. Model rules use the same event coverage as built-in entries.

### Detection boundaries

- Entity rules require a mission population type and a valid initial player owner at `entityCreating`. They skip ambient and unowned entities. Use [OneSync routing bucket lockdown](https://docs.fivem.net/docs/scripting-reference/onesync/#entity-lockdown) when your game mode owns all entity creation in a bucket.
- The resource can cancel qualifying entity creation, explosion, and remote weapon damage events. A weapon block policy records projectile matches for review and cancels matching remote damage events; it does not prevent weapon ownership, local shots, or projectile creation. Other signals are review-only.
- Replicated movement is noisy. The movement rules skip high-latency players, vehicles, ped changes, bucket transitions, and sampling gaps; sustained speed/ascent checks need multiple samples. Add authorized teleport/spawn resources to `Config.Movement.trustedResources` or the active profile's `trustedMovementResources`. Before a server-driven teleport, call `exports.aegis_fivem:GrantMovementGrace(source, 3000)` from that resource's server Lua code. Grace only affects movement and is capped by `Config.Movement.maxGraceMs`.
- This resource does not inspect client processes or claim to detect silent aim, ESP, or every form of cheating. Keep Cfx's protections enabled and enforce permissions, proximity, balances, and inventory in the server resources that own those actions. See [Secure Your Events](https://docs.fivem.net/docs/developers/server-security/).

## Staff workflow and data

- **Incidents** shows recent observations and configured blocks. Open the exact policy or the original live player session from the inspector. Pause auto-refresh to read without the list moving; this does not pause enforcement.
- **Rule catalog** shows resolved policy settings for the running profile. Filter by group and active, disabled, or unavailable state, then open the exact rule's incident history.
- **Online players** links to exact-session history and lets permitted staff kick or permanently ban an active session. **Local bans** allows authorized staff to revoke bans or open their audit history. **Staff audit** lists moderation actions.
- With the default settings, the in-memory feed stores up to 600 incident rows from the last 30 minutes and clears on restart. Repeated signals from the same event type coalesce and show the first observation, last observation, and newest evidence. Per-player row throttling does not disable configured blocks.
- Local bans and, by default, the last 500 staff actions use FXServer's resource KVP storage. Back up FXServer's persistent data when maintaining the server, and keep the resource name unchanged so its KVP namespace remains the same. Ban matching fingerprints are never sent to the dashboard. Unreadable state is logged and left untouched.
- If a moderation write cannot be reconciled with readback, Aegis continues using its last verified in-memory state and stops accepting moderation changes. Check storage and restart the resource, then review the audit and active bans before retrying.

### Device-linked bans (HWID-style)

In `/aegis`, open **Online players**, select an eligible player, and choose **Device-linked ban**. The same `aegis.ban` permission and recorded reason are required. The ban matches the player's Rockstar license or at least two distinct [FiveM server-specific player tokens](https://docs.fivem.net/natives/?_0x54C06897) from that same ban. It does not collect raw hardware IDs or IP addresses. A different account on a shared device can be affected.

The option is available by default, but **Ban locally** still creates a license-only ban. If too few tokens are available, the device-linked action is rejected so staff can decide whether to issue a regular ban. Only hashes are persisted, and existing bans are not retroactively linked. Revoking a device-linked ban removes both forms of matching. Set `Config.Moderation.deviceBans = false` and restart the resource to turn off token collection and matching; stored links are retained and can be re-enabled.

### Upgrading from the JavaScript version

Keep the same resource name. Move any custom JSON rule overrides into the new Lua config: translate `off` to `enabled = false`, and `review` or `block` to `enabled = true` with the matching `action`. `config.json` is no longer read.

If the earlier version wrote `aegis-state.json`, leave it in the resource directory for the first Lua startup. Aegis imports it when no KVP ledger exists and logs success. Verify the bans and audit, then archive the old file separately. The import doesn't change the legacy file or take precedence over existing KVP state.

## Verify on your server

Start on staging in review mode. Confirm that authorized and unauthorized accounts see the expected dashboard behavior, and exercise your real job, spawn, vehicle, combat, and admin teleport flows. Inspect the recorded evidence before enabling a specific block. Test that matching legitimate staging actions are blocked while normal gameplay stays intact, and confirm a local ban survives a resource restart and can be revoked. Repeat after changing FXServer artifacts or server resources.

## Develop the dashboard

Install development dependencies with `npm ci` from the resource directory. On Windows PowerShell, use `npm.cmd` if script execution blocks `npm`.

- `npm run dev`: start Vite, then open the printed localhost URL with `?preview=1`. This preview uses sample data and never sends moderation actions to a server.
- `npm run build`: rebuild `web/dist`, which `fxmanifest.lua` serves to the in-game NUI. Deploy these assets, then restart the resource to load the new version. Node.js is only needed on the development machine.
- `npm test`: rebuild the dashboard and run local tests. The suite exercises Lua 5.4 with mocked FiveM natives and framework exports and tests the bundled dashboard in a DOM harness. It doesn't replace a live OneSync, framework, or CEF session.

The original model catalog was cross-checked against the [Cfx vehicle list](https://docs.fivem.net/docs/game-references/vehicle-models/) and [weapon list](https://docs.fivem.net/docs/game-references/weapon-models/). The [changelog](CHANGELOG.md) links the additional references used for the Kortz model names and hashes.
