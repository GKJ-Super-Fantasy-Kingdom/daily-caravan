# Daily Caravan

Choose one item from a visiting kingdom’s caravan on each eligible morning. In ordinary kingdoms the first daily visit is Day 16 by default, provided the giant gate is open. An optional setting lets the wagon arrive from the configured day while the gate is still closed.

## Installation

Get the released mod from [Thunderstore](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/DailyCaravan/).

1. Open Thunderstore Mod Manager and select your **Super Fantasy Kingdom** profile.
2. Install **Daily Caravan** with its listed dependencies, [BepInExPack](https://thunderstore.io/c/super-fantasy-kingdom/p/BepInEx/BepInExPack/) and [HideManagerGameObject_Config](https://thunderstore.io/c/super-fantasy-kingdom/p/BepInEx/HideManagerGameObject_Config/).
3. Choose **Start modded** and continue an eligible kingdom.

For save and reload details, build commands, and packaging instructions, see the [developer reference](docs/save-and-build.md). See the [contribution guide](CONTRIBUTING.md) to report an issue or propose a change.

[Support GKJ Games on Ko-fi](https://ko-fi.com/gkj_games)

## Features

- Pick one item from the visiting kingdom’s stock. The native merchant cards show each item’s effect and keywords. A white outline marks the card under the pointer or in focus.
- Scheduled wagons, invitations, and the daily caravan share one visit per day. If the Hermit or another guest arrives first, finish that interaction to let the wagon through.
- Replaying the same dawn remembers a selection or decline. A checkpoint that already contains your reward keeps it.

## How to Use

1. With the default settings, open the giant gate on the world map. On the Human map, the day-29 visitor reveals the giant key. Gate progress carries over to future runs in that kingdom. Caravan progression also requires a kingdom best of at least day 14 or a current run on day 15 or later.
2. On an eligible morning, advance the wagon’s dialogue to open its cards. Look for the **Caravan** panel. The day-5 Merchant is a separate visitor who sells resources after you help them.
3. Use the D-pad to focus a card and read its keywords. Confirm with the bottom face button (A on an Xbox controller), press **Enter** on a focused card, or click the card with the mouse. The chosen item appears as a draggable drop.
4. Choose **Minimize** where available. Right-click or use controller **Cancel** (B on an Xbox controller) to reopen the offer. With a controller, focus returns to your last item. **No, thanks!** spends the day’s choice.
5. To change the schedule after the first modded launch, edit `[Schedule]` in `BepInEx/config/sfk.dailycaravan.cfg` and restart the game. `FirstDay = 16` sets the earliest supplemental visit. `AllowBeforeGiantGate = false` keeps the gate requirement. Set it to `true` to allow daily visits while the gate is closed. The kingdom still needs a best day of at least 14 or a current day of at least 15. Native bookings and invitations keep their own dates.

## Compatibility

- Tested on Super Fantasy Kingdom **0.8.070**.
- Standard and Forester’s Charter use the same unlock rules. Challenges keep their authored caravan dates, weekly bookings, and invitations.
- Companion mods are optional. [Weekly Hermit](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/WeeklyHermit/) can share a dawn with the wagon, [Visitor Calendar](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/VisitorCalendar/) 0.1.2 or later reads both schedule settings when forecasting wagons and keeps previously missed days empty, and [Caravan Commissions](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/CaravanCommissions/) handles its own orders and deliveries.
- The wagon draws from the visiting kingdom’s item pool. If another mod changes the stock before a reload, the available cards can change. A pool with fewer than three distinct registered items shows fewer choices.
- With [RightClickSkip](https://thunderstore.io/c/super-fantasy-kingdom/p/ownlyme/RightClickSkip/) 1.2.0, skipping the dawn caption still allows the scheduled visit. [MoreRelics](https://thunderstore.io/c/super-fantasy-kingdom/p/ownlyme/MoreRelics/) 1.1.0 adds relics to a separate pool.

## Screenshots

![Human kingdom caravan offer at 1× with Barrier outlined and its tooltip visible](docs/screenshots/current/human-caravan-1x.png)

**Human · 1×.** Controller Cancel returned focus to Barrier and showed its effect.

![Undead kingdom caravan offer at 1.5× with Ring outlined and its Burn immunity tooltip visible](docs/screenshots/current/undead-caravan-1p5x.png)

**Undead · 1.5×.** Controller Cancel returned focus to Ring and showed its Burn immunity effect.

Both captures use virtual controller input on game 0.8.070.

## Development

Set the build inputs in the [contributor guide](CONTRIBUTING.md#build-and-test) before running the build or package commands.

Build the [mod project](DailyCaravan.csproj) against the installed game and BepInEx profile. Set the MSBuild properties documented in the project when your install paths differ. See the [tests](tests) for available checks.

~~~powershell
dotnet build DailyCaravan.csproj -c Release
python package.py
~~~

The [Thunderstore player guide](thunderstore/README.md) supplies the packaged README.

## Contributing

See the [contributing guide](CONTRIBUTING.md) for workflow and issue reports.

## License and Credits

See the [repository license](LICENSE) for the mod code. Game assets retain their respective ownership.
