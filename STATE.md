---
project: egtk-docs
category: docs
status: active
updated: 2027-01-01
---

## Now

**This site is the primary documentation (Casey, 2027-01-01).** The Markdown guides that shipped in
the package were moved here and deleted. New pages: `enemies.html`, `respawn.html`, `display.html`,
`decals.html` (they share `docs.css`), plus install and troubleshooting sections in `intro.html`.

**Every `?` button in Unity opens an address on this site.** `EGTK_PAGES` in `components.js` and the
`[HelpURL]` lines in `gameToolKit` hold the same mapping. A component without a page opens its own
catalog row, `index.html#ComponentName`. Do not rename a page or section id without changing both.

`EGTK_STARTER` marks the 18 starter components and `EGTK_HIDDEN` the ones no longer in the Add
Component menu. They match the `[AddComponentMenu]` lines in `gameToolKit`.


Caught up with the toolkit as of 2026-10-13. The catalog lists all 75 student-facing
components, and there are dedicated 2D (`2d.html`) and input (`input.html`) pages.

**The catalog lives in `components.js` only.** `index.html` and `intro.html` both render from
it, and every "N components" figure is counted from it at page load (`.egtk-count`). Edit
components there, never in a page — two hand-kept copies is what let the count and the list
drift before.

The site is hand-authored — there is no pipeline from code to these pages, so nothing
updates itself.

**`vr.html` and `vr-patterns.html` document the VR & Desktop template project, not the package.** Its components
(`InputXRTriggerZone`, `InputXRInteraction`, `InputControllerHub`, `PlayerModeSwitcher`, the
`Desktop*` and `VRCanvas*` scripts) live in `Assets/EGTK_VR` of the `VR_EGTK` project and are
deliberately **not** in `components.js`, so the catalog still equals the package. If EGTK_VR
is ever merged into the package, move them into the catalog then. Audit `vr.html` against
`VR_EGTK/Assets/EGTK_VR/Scripts`, and its VR controls against the template's
`XRI Default Input Actions` (A is Jump there, which is why Interact is X/B).

## How the 2026-10-13 audit was done (repeat it after toolkit changes)

1. Every `Component.Member` pair on every page checked against that class's public methods
   and UnityEvents in `gameToolKit/Assets/eventGameToolKit/Runtime`.
2. Every camelCase field/event name checked against serialized fields in the code.
3. Catalog checked to equal the set of `MonoBehaviour` classes minus internal helpers
   (`DialogueUIController`, `ProjectileVelocity`).
4. Behavioural claims read against the code, not the old docs. That found real errors the
   name checks could not: `InputKeyCountdown` counts presses (not a hold),
   `PhysicsPlatformAnimator` moves by transform (not Rigidbody), `FullHeal()` does revive,
   and `InputTriggerZone`'s events are `On Trigger Enter Event` / `On Trigger Exit Event`
   (pages said `On Enter`, `onEnter`, `On Trigger Enter`).

## Next

- Pages still without a deep dive, reachable only through the catalog: spawning, puzzles beyond the example, physics bumpers/force zones (3D).
- `ActionTeleportToTransform` in 2D is marked ⚠️ untested on `2d.html`; update once tried.

## Blocked

- none

## Known issues

- none. (The stale in-package copy `Documentation/egtk-intro.html` was deleted 2026-10-13;
  the site is the only copy of these pages.)
