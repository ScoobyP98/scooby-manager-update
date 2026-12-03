# RDR2 v1.1.1 Beta

This beta targets RDR2 01.32 (CUSA08519 EU and the guarded CUSA03041 US
counterpart). It remains a development release: complete Zark/Ozark parity,
physical gameplay acceptance and stable-release readiness are unfinished.

The release uses the normal production build, not the Premium-enabled test
build. The release feed advertises version and minimum version 1.1.1 with the
beta channel. Compatible older clients enforce the minimum at startup;
successful installation requires restarting the game. Offline policy and
clients that lack the updater cannot be changed retroactively by a feed.

## Fixes and improvements

- Rapid Fire/Bullet Swap rejects callback-revoked shots, nested prepare/finish
  and duplicate polling. Prepared work binds its real script owner and callback.
  Failed trace creation/polls distinguish proven non-entry from uncertain
  entry; uncertain debt is retained instead of reused or silently discarded.
- Infinite Ammo stops immediately when settings, context, catalog, admission
  or native callbacks revoke the operation. Stop retains owned cleanup journals
  and does not recursively write or poll during active work.
- Model-asset lane readiness now asks for positive gateway headroom instead
  of a zero-count check that always failed. Existing ownership and admission
  checks still govern streaming and Legacy Treasure operations.
- TriggerBot retains the source's strict due time through edits and quick
  Off/On, rejects malformed scalar values and rechecks aim/filter/mount/reload
  eligibility before dispatch. Hash Gun now consumes its strict 250ms poll
  interval even without a target and preserves it through edits.
- Current-camera world rendering covers complete Base body components and
  the source roster's exact filled 2D box formula, alongside existing world
  lines, head markers and HeadCircle transport.
- Earlier work includes all nine Vehicle Population Tuning controls, fourteen
  qualified water controls, recording presentation policies, Gravity lifecycle
  corrections, local vehicle recipes, treasure and theme actions.

## Known incomplete work

Eight water controls still lack qualified consumer roles. Online forced
ownership, engine name rewriting and genuine peer/Rockstar-ID sources remain
incomplete. Native text and textured tick sprites need separate late-layout
qualification. Other donor recipes still require semantic review. The global
Ozark-user exclusion rollout is excluded by explicit user request.

The PS4 debug endpoint refused the latest connection; no new console acceptance
was possible. Host tests, static native checks and cross-compilation do not
establish physical effects, replication, inventory payouts, frame time or
end-to-end update installation. Exact build/package receipts and checksums
accompany the release workflow. See [the full unfinished list](UNFINISHED-WORK-2026-12-03.md).

## Installation

Close the game before manual installation. Merge the supplied plugins.ini entry,
copy the SPRX to `/data/GoldHEN/plugins/ScoobyRDR2.sprx`, and preserve account.json,
device.id and existing configurations. The ZIP includes a blank account example
and notification resources. Restart the game after installing. Keep the previous
known package for rollback; do not hot-replace or unload running plugin memory.
