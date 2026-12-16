# Troubleshooting

Start with the server console and the client console (F8): most problems print a line there. For more detail,
turn on [debug mode](#debug-mode).

## The resource doesn't start or does nothing

**Console: `rplab-taxi: framework 'nil' is not supported. Supported: qb, qbx, esx.`**

The framework wasn't running when `rplab-taxi` loaded. Check that:

- `ensure rplab-taxi` comes **after** `qb-core` / `qbx_core` / `es_extended` in `server.cfg`;
- the framework resource has its usual name (`qb-core`, `qbx_core`, `es_extended`). If it's renamed, set
  `Config.Framework = 'qb'` (or `'qbx'`, `'esx'`) in `config.lua`. A renamed resource still has to answer the
  `exports['qb-core']` / `exports.qbx_core` / `exports.es_extended` calls of the bridge, or the bridge files need
  editing.

**Couldn't find resource dependency `ox_lib` / `oxmysql`.** Both are required. Start them before `rplab-taxi`.

## Tables are not created

The tables (`rplab_taxi_*`) are created on start through oxmysql from `sql/install.sql`.

- Check that oxmysql starts before `rplab-taxi` and connects to the database (`mysql_connection_string` in
  `server.cfg`). oxmysql prints connection and query errors in the server console.
- `sql/install.sql not found` means the `sql/` folder is missing from the resource: copy the full folder again.
- The database user needs `CREATE` and `ALTER` rights: missing columns and indexes are added on start.

You can also import `sql/install.sql` by hand. `sql/locations.sql` holds the starter points and is loaded only
when `rplab_taxi_locations` is empty.

## Drivers can't open the tablet

| Message | Cause and fix |
|---|---|
| *This app is for taxi drivers...* | The player doesn't have the job named in `Config.Job.name` (`taxi` by default). The job name must match exactly, including case. Admins open the tablet without the job. |
| *You need a taxi tablet in your pockets* | `Config.Tablet.itemRequired = true` and the player doesn't carry `Config.Tablet.item`. Give the item, or set `itemRequired = false`. |
| ox_lib menu opens instead of the tablet | `Config.Tablet.enabled = false`. `/taxi` then opens the menus; F6 and the phone app still open the tablet. |
| F6 does nothing | The player rebound the key, or another resource uses F6. Check *Settings → Key Bindings → FiveM*, or use `/taxi`. |

**The tablet item does nothing when used.** Check that the item exists in your inventory, that
`Config.Tablet.item` has the same name, and that the item is usable (`useable = true` in qb-core). With
ox_inventory, add `client = { export = 'rplab-taxi.useTablet' }` to the item. See
[Integrations → Tablet item](integrations.md#tablet-item).

**The tablet opens, but the prop isn't in the hands.** See [Entity lockdown](#passengers-or-the-tablet-prop-dont-appear).
The prop is shown on foot only, and only with `Config.Tablet.prop = true`.

## Job problems

- **Another taxi job resource.** `esx_taxijob` (or any other resource built around the `taxi` job) works on the
  same job name. Stop it or give one of them another job.
- **Shift doesn't start.** Going on the line or taking a depot cab sets duty through the framework. If the
  player gets *You need to be on duty*, check that the framework accepts duty changes for this job.
- **ESX: `ESX without job.onDuty: duty is not supported, taxi drivers are always on duty`.** Your ESX Legacy is
  older than the duty support. Everything works, but drivers are always on duty. Update ESX to get duty.

## No NPC orders

Going on the line needs the player in the driver's seat of a vehicle. Then the order search can fail with:

| Message | Cause and fix |
|---|---|
| *You need to be driving a vehicle* | The player isn't in the driver's seat. |
| *No clients within 1000 m* | No free pickup point within `Config.Pickup.searchRadius`. Drive into town, or add points in the tablet (points can be removed by admins). The search repeats every `Config.Line.retryDelay` ms while on the line. |
| *No street clients on this server...* | `Config.Line.npcOrders = false`: the line gets player rides only. |
| *Only company cabs can take orders* | `Config.AllowPersonalVehicles = false`. Rent a cab at a depot. |
| *Orders are taken only in your own car or a company cab* | `Config.AllowUnownedVehicles = false` and the car isn't in `player_vehicles` / `owned_vehicles`. A garage with its own table needs `Bridge.IsOwnedVehicle` changed in the bridge. |
| Tariff requirement messages (condition, price, list) | The car doesn't fit the tariff. The base tariff needs 75% condition (`minCondition = 0.75`). Repair the car or pick another tariff. |

**A car only gets the base tariff.** The vehicle has no price in the catalog. Tariffs use QBCore / Qbox shared
vehicles or the ESX `vehicles` table. Fill `Config.VehiclePrices` or set `Config.GetVehicleInfo`. On ESX the
console says ``ESX `vehicles` table not readable`` when that table is missing.

**The Business tariff has no cars.** It takes cars from an admin list and the `executive` catalog category, which
many catalogs don't have. Add cars in the tablet (admin section for tariff vehicles) or with `/taxiadmin` while
sitting in the car.

## Passengers or the tablet prop don't appear

Passengers and the tablet prop are created on the client. With `sv_entityLockdown strict` the server blocks
them. Use `relaxed` or turn the lockdown off.

## Rented cab: no keys or no fuel

Keys and fuel are given for depot cabs only.

- **Keys.** `'auto'` takes the first running resource from `qbx_vehiclekeys`, `qb-vehiclekeys`,
  `wasabi_carlock`, `qs-vehiclekeys`, `mk_vehiclekeys`. If you run two of them, the first one in this list wins:
  set `Config.Keys` to the one you use. Another key resource needs `Config.Keys = 'custom'` and
  `Config.GiveKeys` ([Integrations → Custom keys](integrations.md#custom-keys)). `wasabi_carlock`,
  `qs-vehiclekeys` and `mk_vehiclekeys` follow the vendor's docs and are not tested; if their API differs in
  your version, use `'custom'`.
- **Fuel.** The cab is filled to 100 through `ox_fuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, `qb-fuel` or
  `LegacyFuel`. Another fuel resource may reset the native fuel level; set `Config.Fuel` to the right one, or
  edit `Bridge.SetFuel` in `bridge/client/common.lua`.

`Config.Keys`, `Config.Fuel` and the other integration settings are read once on load: set them in `config.lua`,
not in the overrides file.

## The phone app is missing

- **Which phone.** Only `lb-phone` and `qs-smartphone-pro` get the app automatically. Other phones need the
  `PhoneAppUrl()` export in an iframe; qb-phone forks need a patch; npwd has no adapter. See
  [Integrations → Phones](integrations.md#phones).
- **`Config.Phone.adapter = false`** turns the app off.
- **Renamed phone resource.** Set `Config.Phone.adapter = 'lb'` (or `'qs'`) **and**
  `Config.Phone.resource = 'your-phone'`. With `'auto'` only the stock names are checked.
- **The phone rejected the app.** The client console (F8) prints `phone app: <resource> did not take the app
  (...)`. Your phone version may want other fields: `bridge/client/phone.lua` is open to edit. Both adapters
  follow the vendor's docs and are not tested.
- **The phone was started after a delay.** The app registers a second after `rplab-taxi` starts and again
  whenever the phone resource starts. Restarting the phone re-adds it.

Players without a phone can always use `/taxicall` (if `Config.Rides.command` isn't `false`).

## Wrong language

- The language comes from `Config.Locale`. With `'auto'` it follows the ox_lib convar `ox:locale`. Use `setr`
  (not `set`) so clients get it too:

  ```cfg
  setr ox:locale "de"
  ```

- Or set it directly: `Config.Locale = 'de'`. Codes: `en`, `ru`, `de`, `fr`, `es`, `pt-br`, `pl`, `tr`, `it`,
  `nl`, `cs`. The code must match a file in `locales/`.
- `Config.Locale` is read on load: it doesn't work from the overrides file.

See [Localization](localization.md).

## Admin sections are missing

The tablet shows admin sections (points, tariff vehicles, depots, complaints, constructor) only to admins. A
player is an admin with the ACE `rplab.taxi.admin`, the ACE `command`, or the framework's admin rights (QBCore
`god` / `admin`, Qbox `group.admin`, ESX group `admin` / `superadmin`).

```cfg
add_ace group.admin rplab.taxi.admin allow
add_principal identifier.license:xxxxxxxx group.admin
```

Admin rights are checked when the tablet opens: close and reopen it after changing them.

## Wrong night bonus or robbery hours

The time of day bonus, the robbery night multiplier and the night hours use the client's game clock. If your
time / weather resource keeps the hour on the server, set `Config.GetGameHour`:

```lua
Config.GetGameHour = function() return GlobalState.currentTime.hour end
```

Adapt the expression to where your resource keeps the hour.

## Leaderboard shows "Driver #N"

Offline names come from `players.charinfo` (QBCore / Qbox) or `users.firstname` / `users.lastname` (ESX with
esx_identity). Without those columns, override `Bridge.GetCharacterNames` in the server bridge. The board is
rebuilt every `Config.Leaderboard.refreshMinutes` (60), so new drivers appear with a delay.

## Item rewards can't be added or given

- The constructor checks reward items with the inventory. The item has to exist in ox_inventory or in the
  framework's items.
- On Qbox items always go through ox_inventory; without it items can't be given.
- A full inventory doesn't lose the reward: it stays in the inbox to claim later.

## Settings from the overrides file don't apply

| Console | Fix |
|---|---|
| `config overrides: <path> not found (expected "resource/file.lua")` | The convar must be `resource-name/path/inside.lua`, and that resource folder must exist. |
| `config overrides from <path> failed: ...` | A Lua error in your file. The message has the line. |
| `config overrides: Config.<key> only changes the server side, the client keeps config.lua` | The key is picked on load (`Framework`, `Locale`, `Debug`, `Target`, `Keys`, `GiveKeys`, `Fuel`, `Notify`, `TextUI`, `Inventory`). Set it in `config.lua`. |
| No `config overrides loaded` line | The convar isn't set. Use `set rplab_taxi_overrides "..."` before `ensure rplab-taxi`. |

The console also warns about values it can't use (for example an account that isn't `cash` or `bank`) and about
a first tariff with a fee or a minimum rating.

## Debug mode

Turn it on in `server.cfg` and restart the resource:

```cfg
setr rplab:debug 1
```

or set `Config.Debug = true` in `config.lua`. With debug on:

- the resource prints extra info to the console (for example which phone took the app);
- the command `/taxidebug` (admins only) shows the detected framework, your job, duty, cash and bank, and puts a
  test interaction point at your feet. Use it to check that the target (or "press E") works.

<!-- screenshot: /taxidebug notification with framework, job and duty -->

Turn debug off on a live server: it's noisy.
