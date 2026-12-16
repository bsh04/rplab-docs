# RPLab Taxi

`rplab-taxi` is a taxi job for FiveM. Drivers take NPC passengers and calls from other players, earn by a meter,
build a rating and unlock better tariffs. Owners without a car rent a cab at a taxi depot. Everything is
run from one UI that opens as a tablet and as a phone app.

The resource is protected with Asset Escrow. `config.lua`, `locales/`, `bridge/` and `sql/` stay open, so you
can configure it, translate it and adapt it to your framework or scripts.

<!-- screenshot: the tablet open in a cab, summary page with the earnings chart -->

## Highlights

- **Tariffs with requirements.** Economy, Comfort, Comfort+ and Business by default. Higher tariffs are paid
  once and need a minimum rating, a minimum vehicle condition, a minimum vehicle price, or a vehicle from an
  admin list / catalog category. Business passengers wait for the driver to get out and open the door.
- **About 1000 pickup points**, seeded on the first start and edited in game. Admins add and remove points;
  drivers propose new ones or complain about bad ones, and admins accept or reject the requests in the tablet.
- **Driver rating** as the average of the last 50 trips (`Config.Rating.window`). A trip loses rating for
  collisions, body damage, speeding with a cautious passenger, being late for a hurried one, or a picky
  passenger.
- **The line.** Go on the line and the next order is searched after every finished one. NPC trips in a row
  give a streak bonus (`Config.LineStreak`).
- **Time of day multipliers** for night and rush hours (`Config.TimeOfDay`).
- **Groups of 2–3 passengers** at one point, driven one after another, each with its own meter and rating.
- **NPC passenger traits:** hurried (a timer, bonus or penalty), picky (a random rating cut), cautious (a speed
  limit they ask you to keep).
- **Robbery of the driver.** A client may threaten you at the pickup or snatch valuables at the drop-off and
  run. Cash and configurable items; kill the robber to get the loot back.
- **Taxi depots.** An operator NPC rents out cabs with rent per period of online time, an optional deposit and
  a commission on every fare. Depots, spawn spots and terms are edited by admins in the tablet.
- **Player-to-player rides.** A player calls a cab in the app (or with `/taxicall`); a driver on the line takes
  the offer, and the fare is fixed when the driver accepts. Tips, comments, cancel fees and complaints are included.
- **Tasks, challenges and rewards** built by admins in the tablet constructor, without config edits or restarts.
  Rewards wait in the player's inbox.
- **Leaderboard** by trips, earnings, streak, rating, distance, tips and best trip.
- **One UI** as a tablet (`/taxi`, F6) and as a phone app.
- **11 languages:** English, Russian, German, French, Spanish, Brazilian Portuguese, Polish, Turkish, Italian,
  Dutch, Czech.
- **QBCore, Qbox and ESX Legacy** through an open bridge.

## Supported resources

"Auto" means the resource is picked up when it runs; see [Integrations](integrations.md) to force one.

| Area | Resource | Status |
|---|---|---|
| Framework | QBCore (`qb-core`) | Supported |
| Framework | Qbox (`qbx_core` 1.24+) | Supported |
| Framework | ESX Legacy (`es_extended`) | Tested on 1.16. Duty needs `job.onDuty` of newer versions |
| Required | `ox_lib`, `oxmysql`, OneSync | Required |
| Target | `ox_target`, `qb-target` | Supported. Without one, players walk up and press E |
| Fuel | `ox_fuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, `qb-fuel`, `LegacyFuel` | Supported |
| Keys | `qbx_vehiclekeys`, `qb-vehiclekeys` | Supported |
| Keys | `wasabi_carlock`, `qs-vehiclekeys`, `mk_vehiclekeys` | Follows the vendor's docs, not tested |
| Keys | anything else | `Config.Keys = 'custom'` with your own function |
| Inventory | `ox_inventory` | Supported (required on Qbox) |
| Inventory | framework inventory (qb-inventory, ps-inventory, lj-inventory, ESX) | Supported through the framework's item functions |
| Notify / text UI | ox_lib | Default |
| Notify / text UI | QBCore notify and DrawText (on QBCore), `esx_notify` / `esx_textui` (on ESX) | Used when running, unless `Config.Notify` / `Config.TextUI` = `'ox'` |
| Phone | `lb-phone` | App registers itself. Follows the vendor's docs, not tested |
| Phone | `qs-smartphone-pro` | App registers itself. Follows the vendor's docs, not tested |
| Phone | other iframe phones, qb-phone forks | Load `exports['rplab-taxi']:PhoneAppUrl()` in the phone's iframe |

## Documentation

- [Installation](installation.md): requirements, install steps, things to check, updating.
- [Configuration](configuration.md): every option of `config.lua` and the overrides file.
- [Integrations](integrations.md): target, fuel, keys, inventory, phones, tablet item, radial menus.
- [Player guide](player-guide.md): how drivers and passengers use the resource.
- [Admin guide](admin-guide.md): points, tariffs, depots, the constructor.
- [Localization](localization.md): languages, editing texts, adding a language.
- [Developer API](developer-api.md): exports, events, the bridge.
- [Troubleshooting](troubleshooting.md): common problems and how to fix them.
