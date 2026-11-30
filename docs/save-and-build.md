# Save and Build Reference

## Save Behavior

Daily Caravan stores the visiting kingdom and final decision under your mod manager profile's `BepInEx/config/DailyCaravan/` folder. Records are keyed by game profile, kingdom run, day and the loaded checkpoint. Keep this folder with the corresponding game saves when moving a run.

On a replay of the same dawn, the game draws from the visiting kingdom's current item pool using its seeded picker. The same pool and choice setting repeat the same native offer. Content mods can change the available choices. Fresh draws offer at most the configured number of distinct registered items. An empty pool can be declined.

A recorded decline stays closed. A checkpoint that already contains a reward keeps it. When you replay an earlier dawn, Daily Caravan restores a standard recorded drop once. If the item is unavailable or another plugin controls card selection or item grants, the current picker handles the choice again. Commission deliveries use Caravan Commissions' own callback and save rules.

On reload, unresolved supplemental offers follow the current schedule and progression rules. Native bookings use the game's schedule. A recorded invitation can still arrive before `FirstDay`. Older unresolved records lack a visit origin and need an eligible dawn, a native booking or a new invitation. Completed selections and declines survive a schedule change.

## Configuration and Calendar Integration

Settings are bound under BepInEx plugin GUID `sfk.dailycaravan`. Existing config files retain their saved values and receive defaults for missing entries. Restart after editing the file. Schedule settings apply when evaluating dawn, including on Continue. A live configuration change leaves a visit that has already been queued in place. The choice limit applies when native stock is freshly drawn. It leaves a minimized native offer's existing card list in place on reopen.

| Section | Key | Default | Values |
| --- | --- | --- | --- |
| Schedule | `FirstDay` | `16` | 1–999 |
| Schedule | `AllowBeforeGiantGate` | `false` | `true`, `false` |
| Schedule | `VisitIntervalDays` | `1` | 1–14 |
| Schedule | `EnableSupplementalVisits` | `true` | `true`, `false` |
| Offers | `ChoicesPerOffer` | `3` | 1–3 |

With Daily Caravan loaded, a day is due for a supplemental visit when `EnableSupplementalVisits` is true, the run is outside a challenge, `day >= FirstDay`, and `(day - FirstDay) % VisitIntervalDays == 0`. The gate must be open or `AllowBeforeGiantGate` must be true, and the game must allow caravans. Missing a due date leaves the cadence anchored to `FirstDay`. Calendar integrations can read these typed entries from the loaded plugin's BepInEx config. Use the listed defaults when an older loaded build lacks the new keys. Native bookings, invitations, and recorded arrivals still contribute independently to the calendar.

The stock cap applies to the fresh native draw in `GuestCaravan.Reroll`, including native scheduled, invited and challenge caravan offers. It preserves the order and weights supplied by `GuestCaravan.GetItems`. A mod that renders its own stock or skips the native draw owns its inventory and count. Caravan Commissions supplies ordinary stock through its `Reroll` prefix and owns the separate comparison and delivery stock.

The game awards its caravan faith bonus when the picker first opens. Daily Caravan records the resource type and amount separately from the card decision, including when you decline. Loading an earlier dawn restores the recorded bonus once. Older records created before bonus tracking began have no amount to restore.

Content mods that grant a direct effect from a native caravan card can call `DailyCaravanPlugin.TryGrantProviderReward(card, apply)` during selection. Supply the active `UICardItem` and a synchronous `Func<bool>` that returns true after applying the effect or false if it made no change. Daily Caravan invokes it only for an available caravan choice. The provider owns saving the effect in game data. A checkpoint containing the successful choice stays closed, and replaying a pre-grant dawn lets the provider apply a choice again. Zero-drop providers need this integration to distinguish successful effects from vetoes.

## Build and Verify

The project targets .NET Standard 2.1. Set `GameDir` and `ProfileDir` as shown in the [contribution guide](../CONTRIBUTING.md#build-and-test). Building writes to this project.

```powershell
dotnet build DailyCaravan.csproj -c Release
dotnet run --project tests/ScheduleChecks -c Release
python package.py
```

The local-import package is `dist/DailyCaravan-0.1.6.zip`.

## Gate Setting Test

On a copy of a Day 22 save with the gate closed, Continue opened on Day 23. With `AllowBeforeGiantGate = true` and `FirstDay = 16`, Days 23, 24, and 25 each brought one caravan and one item. With the default gate setting, no daily caravan arrived on Day 23.

## Contributing and License

Bug reports and pull requests are welcome. The contribution guide covers local testing and reporting. [Contribution guide](https://github.com/GKJ-Super-Fantasy-Kingdom/daily-caravan/blob/main/CONTRIBUTING.md)

The original mod code is available under the MIT License. Super Fantasy Kingdom, its game assets, and third-party dependencies retain their respective licenses and ownership. [MIT License](https://github.com/GKJ-Super-Fantasy-Kingdom/daily-caravan/blob/main/LICENSE)
