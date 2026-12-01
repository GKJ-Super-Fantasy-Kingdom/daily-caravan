# Changelog

## 0.1.7 - 2026-12-01

- Verify compatibility with Super Fantasy Kingdom 0.8.071.
- Ask players to report an issue only if they encounter a problem while using the mod on an unverified build.

## 0.1.6

- Added a supplemental visit interval of 1–14 days, counted from the configured first day.
- Added an option to use only native caravan bookings, invitations, and challenge dates.
- Added a limit of 1–3 choices in fresh native item offers. Each visit still grants one item.
- Made the startup message report the version from BepInEx plugin metadata.

## 0.1.5

- Made the reward icons easier to read. A white stepped outline marks the card under the pointer or in focus.
- Restored focus to the last item when you reopen a minimized offer with controller Cancel.
- Updated the package icon and screenshots and verified the approved behavior on Super Fantasy Kingdom 0.8.070.

## 0.1.4

Clarify the mod’s description and compatibility for players.

## 0.1.3

- Daily visits in ordinary kingdoms start on Day 16 by default once the giant gate is open. Set `AllowBeforeGiantGate = true` in the Schedule section to allow visits before opening the gate. The normal caravan progression check still applies.
- Visitor Calendar 0.1.2 forecasts these visits without filling in missed days.

## 0.1.2

- Shortened checkpoint filenames so caravan decisions save in long Windows mod-manager profile paths. Existing readable records still load.
- Clarified how invitations work before the giant gate opens.

## 0.1.1

- Added the game's caravan portrait beside the title of ordinary item offers.
- Set initial controller focus to the first offered item so its description is available when the wagon opens.
- Kept longer keyword descriptions clear of the rightmost card and its kingdom badge at 1.5Ã— UI scale.

## 0.1.0

- Added a configurable daily caravan for unlocked kingdoms and a shared limit for scheduled and invited visits.
- Kept challenge guest schedules and queued arrivals behind active guests, dialogue and overlays.
- Added checkpoint records for replaying offers, selections and declines through the native game UI.
- Updated local compatibility handling for changing item pools, short offers, dawn skips, and provider-controlled grants.
- Kept native caravan keyword explanations clear of item cards when space is available below the HUD.
- Rechecked unresolved daily visits after schedule changes, tracked provider-confirmed direct rewards, and preserved the native faith bonus across dawn replays and checkpoints.
- Included the contribution guide in the local-import package.
