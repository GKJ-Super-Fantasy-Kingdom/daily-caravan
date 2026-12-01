# Daily Caravan

Pick one item from a visiting kingdom’s caravan. By default, supplemental caravans start on Day 16 in ordinary kingdoms with the giant gate open. You can change their cadence, allow them before the gate opens, or keep only the game’s own visits.

## Features

- Pick one item from the visiting kingdom’s stock. The native merchant cards show each item’s effect and keywords. A white outline marks the card under the pointer or in focus.
- Scheduled wagons, invitations, and the daily caravan share one visit per day. If the Hermit or another guest arrives first, finish that interaction to let the wagon through.
- Replaying the same dawn remembers a selection or decline. A checkpoint that already contains your reward keeps it.

## How to Use

1. With the default settings, open the giant gate on the world map. On the Human map, the day-29 visitor reveals the giant key. Gate progress carries over to future runs in that kingdom. Caravan progression also requires a kingdom best of at least day 14 or a current run on day 15 or later.
2. On an eligible morning, advance the wagon’s dialogue to open its cards. Look for the **Caravan** panel. The day-5 Merchant is a separate visitor who sells resources after you help them.
3. Use the D-pad to focus a card and read its keywords. Confirm with the bottom face button (A on an Xbox controller), press **Enter** on a focused card, or click the card with the mouse. The chosen item appears as a draggable drop.
4. Choose **Minimize** where available. Right-click or use controller **Cancel** (B on an Xbox controller) to reopen the offer. With a controller, focus returns to your last item. **No, thanks!** spends the day’s choice.
5. To change the schedule after the first modded launch, edit `[Schedule]` in `BepInEx/config/sfk.dailycaravan.cfg` and restart the game. `FirstDay` sets the first possible date (1–999, default 16). `VisitIntervalDays` sets the time between dates (1–14, default 1). For example, a start of 16 and interval of 3 makes Days 16, 19, and 22 eligible. `AllowBeforeGiantGate = true` lets visits happen while the gate is closed, subject to caravan progression. Set `EnableSupplementalVisits = false` to keep only native bookings, invitations, and challenge dates.
6. In `[Offers]`, set `ChoicesPerOffer` to 1–3 (default 3). This limits fresh native item draws to that many distinct eligible items. You still pick one item. Reopening a minimized offer in the same session keeps its cards.

## Screenshots

![Human kingdom caravan offer at 1× with Barrier outlined and its tooltip visible](https://raw.githubusercontent.com/GKJ-Super-Fantasy-Kingdom/daily-caravan/711a35fa718518cc82c9e8f7b472c18d805dffb4/docs/screenshots/current/human-caravan-1x.png)

**Human · 1×.** Controller Cancel returned focus to Barrier and showed its effect.

![Undead kingdom caravan offer at 1.5× with Ring outlined and its Burn immunity tooltip visible](https://raw.githubusercontent.com/GKJ-Super-Fantasy-Kingdom/daily-caravan/711a35fa718518cc82c9e8f7b472c18d805dffb4/docs/screenshots/current/undead-caravan-1p5x.png)

**Undead · 1.5×.** Controller Cancel returned focus to Ring and showed its Burn immunity effect.

Both captures use virtual controller input on game 0.8.070.

## Compatibility

Runs on Super Fantasy Kingdom **0.8.071**.

- Tested on Super Fantasy Kingdom **0.8.070**.
- Standard and Forester’s Charter use the same unlock rules. Challenges keep their authored caravan dates, weekly bookings, and invitations.
- Companion mods are optional. [Weekly Hermit](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/WeeklyHermit/) can share a dawn with the wagon. [Visitor Calendar](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/VisitorCalendar/) 0.1.2 reads the start day and gate setting. Accurate forecasts for custom intervals and native-only mode require a calendar build that supports the new schedule keys.
- The wagon draws from the visiting kingdom’s current item pool. If another mod changes the stock before a reload, the available cards can change. Mods that replace the draw can set their own choice count. [Caravan Commissions](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/CaravanCommissions/) owns its ordinary draw, comparison and delivery while its replacement picker is active.
- With [RightClickSkip](https://thunderstore.io/c/super-fantasy-kingdom/p/ownlyme/RightClickSkip/) 1.2.0, skipping the dawn caption still allows the scheduled visit. [MoreRelics](https://thunderstore.io/c/super-fantasy-kingdom/p/ownlyme/MoreRelics/) 1.1.0 adds relics to a separate pool.

## Installation

1. Open Thunderstore Mod Manager and select your **Super Fantasy Kingdom** profile.
2. Install **Daily Caravan** with its listed dependencies, [BepInExPack](https://thunderstore.io/c/super-fantasy-kingdom/p/BepInEx/BepInExPack/) and [HideManagerGameObject_Config](https://thunderstore.io/c/super-fantasy-kingdom/p/BepInEx/HideManagerGameObject_Config/).
3. Choose **Start modded** and continue an eligible kingdom.

[Support GKJ Games on Ko-fi](https://ko-fi.com/gkj_games)
