# Aegis changelog

## 0.6.0 — 2026-12-11 — Device-linked bans

- Added a separate **Device-linked ban** action that uses FiveM's server-specific player tokens. Staff still need `aegis.ban`, a reason, and a valid target session.
- A device-linked ban matches the original Rockstar license or at least two distinct token fingerprints from the same ban. Unavailable tokens do not stop existing license bans from working. Staff get an explicit rejection if there aren't enough tokens to issue a device-linked ban.
- Stored token fingerprints are SHA-256 hashes. Raw tokens and fingerprints are not sent to staff clients. Local Bans and Staff Audit show only the ban type.
- Regular bans and existing KVP records remain license-only. No migration or retroactive linking is required. Revoking a device-linked ban removes both forms of matching.
- Fixed join-time ban checks using the online-player ID limit. Checks now accept FiveM's temporary connection ID, including values above 65534.
- Set `Config.Moderation.deviceBans = false` to disable the device action and token matching without discarding existing records.

## 0.5.0 — 2026-12-11 — Investigation tools and stability

This release keeps the build 3889 catalog and its 266 rules. It improves how staff investigate matches and how Aegis behaves when a player, network request, or storage operation fails mid-workflow. No new automatic enforcement or reputation system is enabled.

### Staff console

- Added the read-only **Rule catalog**. Staff can inspect the effective rule for the current framework, including its action, thresholds, rate window, model, minimum content build, and whether a job exemption applies.
- Search rules by name, ID, or group. Filter by group and by active, disabled, or unavailable status. A disabled rule and a rule gated by the server's content build are shown separately.
- An incident can open its exact rule. A rule can open the matching incident history. These links use the full rule ID, not text search.
- The Online players inspector can open incident history for the selected session. The filter uses the session token so it does not mix in a different player who later takes the same server ID.
- Local bans can open their related staff audit entries using the ban reference. Raw Rockstar identifiers and their stored fingerprints stay out of dashboard snapshots.
- All five sections support server-side pages. The server checks for another matching row after filling the page, so an exactly full last page no longer implies more results.
- Online players are sorted by numeric server ID, and rules by rule ID. Incidents, bans, and audit entries retain their newest-first order.
- Changing filters returns to page one. Exact session and rule filters stay active when you edit search text; use **Clear filters** to remove them. If a live list shrinks, an empty later page still lets you navigate back.
- **Pause feed** freezes automatic incident refresh locally so staff can read evidence without rows changing. Staff can still page and filter, or resume to fetch immediately. Switching to another section restores normal polling. Pause never affects server-side detection, blocking, or retention.
- Fixed slow dashboard requests getting replaced before they could finish. A poll waits for a response or timeout rather than repeatedly invalidating the in-flight response. Responses from an old tab or filter are still ignored.
- The console now reflects the server's self-moderation restriction: your own session is displayed as protected.

### Detection and sampling fixes

- A repeat match outside its merge window creates a new incident without discarding the previous group early. Both remain available until ordinary retention or capacity eviction removes them.
- Expiring an older group can no longer remove the merge index for its newer replacement. Repeats inside the newer group's window still coalesce correctly.
- Incident pages apply exact rule and session filters alongside existing search, group, and outcome filters.
- Movement sampling now yields between batches instead of processing every player at once. Set the batch size with `Config.Movement.batchSize` (default 32, range 1–128). Existing config files use the default automatically.
- A runtime error while sampling one player clears that player's movement streak without ending the sweep. Other players continue to be sampled.
- The incident overview reports sample errors when they occur. Diagnostic logs are throttled to one movement-sampler error per 30 seconds; ordinary ineligible samples do not increase the counter.
- Connected names that become blank after normalization get a `Player #ID` display fallback, so the session stays trackable.

### Moderation and recovery

- A write is considered committed only when the stored value can be read back and matches the candidate. A setter error after a verified write no longer makes a committed action look unsuccessful.
- If readback confirms storage retained the previous value, the action is reported as rejected and can be retried. If readback fails or returns an unexpected value, moderation writes pause until a resource restart. The last verified in-memory state remains in use.
- Kick and ban still record the decision before disconnecting a player. If the disconnect call raises after the commit, the console reports that the action was recorded but the live disconnect failed.
- A rate-limited staff action now returns an explicit result with its request ID instead of timing out silently.
- The reason field shows the same 160-byte UTF-8 limit enforced by Lua. Over-limit reasons are rejected instead of silently truncated, including when written in multibyte scripts.
- The moderation ledger format and storage key are unchanged. Existing bans and audit entries require no migration. Existing ACE permissions and exact-session action checks are unchanged.

### Deploy and verify

1. Deploy the updated resource and bundled `web/dist` together. Keep the same resource name so FXServer uses the existing moderation storage.
2. Restart `aegis_fivem` and open `/aegis`. Compare the displayed counts with the startup log and spot-check a rule from each state relevant to your build and profile.
3. On staging, review a player session and follow the session, rule, and ban-audit links. Page through a list and check that pausing the feed does not affect detection on the server.
4. If staff see **Storage state could not be verified**, check the audit and ban list after storage is restored and the resource restarted before repeating the action.

The local suite covers old and new configs, rule and session filters, exact last-page handling, slow responses and reconnection, grouped incident retention, movement faults, UTF-8 reasons, and verified, rejected, and uncertain moderation writes. Live OneSync event delivery and FiveM browser behavior still need staging validation.

## 0.4.0 — 2026-12-10 — The Kortz Center Heist compatibility

This release targets the latest GTA V content build listed in the [Cfx server commands reference](https://docs.fivem.net/docs/server-manual/server-commands/#sv_enforcegamebuild-build): **3889**, also known as `mp2026_01`. The [Cfx release announcement](https://forum.cfx.re/t/support-for-gta-online-the-kortz-center-heist-update-is-available-now/5422124) distinguishes the content selected by `sv_enforceGameBuild` from the client executable. The dashboard and startup log report the content selection, not the executable version or FXServer artifact number.

### Detection catalog

- The catalog increases from 246 to **266 configurable rules**: 22 behavior rules, 224 vehicle model rules, and 20 weapon model rules.
- The default active count increases from 43 to **48**. Default blocking remains zero. Model policies and behavior rules are not equivalent to independent cheat signatures.
- Added the `kortz-vehicles` group, off by default. Its 14 members can be enabled separately or as a group. A vehicle match means a policy matched a mission entity, not that owning or using that vehicle is inherently suspicious.
- Added the following title-update models, cross-checked against the [vehicle list](https://gtax.dev/browser/vehicles/dlc/mp2026_01_dlc) and [published model hashes](https://rage.mp/forums/topic/26764-the-kortz-center-heist-hashes/):
  - `caracara3` — Caracara (Armored)
  - `cartuccia` — Cartuccia GT
  - `driftcoquette` — Coquette drift variant
  - `driftdominator8` — Dominator GTT drift variant
  - `driftelegy` — Elegy Retro Custom drift variant
  - `estride` — E-Stride
  - `horus` — Horus
  - `laufer` — Laufer
  - `lrcgt` — LRC GT
  - `merula` — Merula
  - `polignus` — Ignus Pursuit
  - `trflat2` — covered trailer
  - `velenogt` — Veleno GT
  - `warden` — Warden
- The 14 rules require a reported content build of at least 3889. Older and unknown builds retain the rest of the catalog, including already configured enforcement. A newer numeric build can use the rules but is labeled newer than the reference.
- Aegis reads, but never changes, `sv_enforceGameBuild`. It resolves documented aliases and accepts the legacy `3717` number as the `3751` content family.

### New review-only behavior rules

- `damage.override-rate` tracks repeated positive, explicit damage overrides separately from overall remote damage rate. Default: more than 24 in 4 seconds.
- `damage.multi-target-rate` tracks repeated damage requests naming more than one distinct target. Default: more than 12 in 4 seconds.
- `damage.cross-bucket` checks whether a currently resolved target is in a different routing bucket. Off by default. Entity removal and routing transitions can make this signal noisy; it is not proof of a hit.
- `explosion.damaging-rate` tracks explosions reporting positive damage separately from cosmetic explosions. Default: more than 16 in 4 seconds.
- `explosion.silent-rate` tracks explosions explicitly marked inaudible with positive reported damage. Default: more than eight in 4 seconds.
- `move.vertical-jump` records large vertical displacement in either direction between comparable on-foot samples. Default: more than 90 units. Review staging evidence from falls, elevators, and legitimate teleports.
- The five default-enabled additions inherit their group's enabled flag. They do not inherit an existing group block action. All six enforce review-only semantics.

### Detection handling and evidence

- Remote damage combines Cfx's documented [`hitGlobalId` and `hitGlobalIds` fields](https://docs.fivem.net/docs/scripting-reference/events/server-events/#weapondamageevent), deduplicates positive numeric network IDs, and ignores invalid entries. The primary target is considered even when the list is absent.
- Damage target analysis samples the primary ID and the first 128 list positions. Evidence reports the number of unique IDs observed in that bounded sample, not the number of successful hits.
- Bucket matching uses server-side routing state and a configurable lookup budget (`Config.Damage.targetLookupLimit`, default eight, maximum 16). Missing entities do not count as a mismatch. Lookups are skipped when the rule is disabled.
- Damage and projectile observations remain separate even when both match the same weapon policy. Projectile telemetry still cannot cancel an event in Aegis.
- Damage evidence distinguishes explicit override amounts from default damage and includes the unique reported target count. Explosion evidence preserves the audible and invisible flags when supplied.
- Movement evidence includes signed vertical change and horizontal displacement. Flagged discontinuities reset sustained movement streaks. Turning off horizontal displacement detection no longer suppresses sustained speed checks.
- Incident rows coalesce by session, rule, outcome, and event type. A merged row keeps its original time, updates the last observation, and displays the newest evidence. Expired rows are removed during writes and dashboard reads.
- The incident search accepts both numeric server IDs and `#`-prefixed IDs. Event names can also be searched.
- The incident dashboard shows the content build, build-gated unavailable rules, review matches, block matches, and throttled rows. Match counters are per rule since the resource started, not unique player or canceled event counts. Throttling prevents new rows from being recorded but does not stop configured blocks.

### Upgrade and validation

1. Keep the existing resource name and back up your config and FXServer persistent data. No moderation ledger migration is required.
2. Deploy the resource, including the bundled `web/dist` assets. An existing 0.3 config can keep its overrides; the Lua compiler supplies missing 0.4 defaults. Merge new fields from the sample config if you want to tune them.
3. Restart `aegis_fivem`. Confirm the startup summary reports the expected framework, content build, and blocking count. A change to `sv_enforceGameBuild` itself requires restarting FXServer.
4. Open `/aegis` from an authorized account. Confirm build state in the incident overview and check representative legitimate combat, entity creation, explosion, and movement workflows on staging.
5. To evaluate the new vehicles, enable `kortz-vehicles` temporarily in review mode. Check actual allowed garage, job, and admin spawns before opting into any model blocks.
6. If review is noisy, disable the individual rule or tune its threshold or rate window. The existing job exemption and trusted server-resource grace mechanisms still apply where appropriate.

Automated coverage includes build aliases and gating, all 14 model hashes, old config fallback, target normalization, bucket lookup limits, independent rate windows, movement handling, incident aggregation, dashboard rendering, and the previous moderation and storage regressions. Use live OneSync staging to verify actual event delivery and FiveM's embedded browser.
