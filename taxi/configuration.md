# Configuration

All settings live in `config.lua` (open, not escrowed). This page goes through it section by section in
file order. Defaults are the values shipped in `config.lua`.

Units used below: distances in **meters** unless the name says miles; `...Seconds` / `...Sec` in seconds,
`...Minutes` in minutes, `...Ms` / `...Delay` in milliseconds; chances are shares `0..1` (`0.05` = 5%)
unless the name says percent. Money is in your framework's currency, shown with `Config.Currency`.

Some settings are also edited in game by admins and stored in the database (depots, pickup points, tariff
vehicle lists, events, and the **Balance** page). Those are described in the [Admin guide](admin-guide.md).

## How to change settings without losing them on update

When you replace the resource with a new version, your edits to `config.lua` are gone. Keep them in a file
of your own instead.

### The overrides file

1. Create a file in any resource of yours. The resource only has to exist in `resources/`; it doesn't have
   to be started. Example: `resources/my-config/rplab-taxi.lua`.
2. Point the convar at it in `server.cfg` (format `resource/path/inside/it.lua`):

   ```cfg
   set rplab_taxi_overrides "my-config/rplab-taxi.lua"
   ```

3. Write plain Lua with `Config` in scope. Change only what you need:

   ```lua
   -- my-config/rplab-taxi.lua
   Config.Currency = '€'
   Config.Meter.pricePerMile = 120.0
   Config.TripRewards = { { item = 'cryptostick', chance = 0.05, count = 1 } }
   Config.Robbery.valuables[#Config.Robbery.valuables + 1] = { item = 'cryptostick', chance = 0.02, take = 1 }
   ```

On start the server console prints `config overrides loaded from my-config/rplab-taxi.lua`. If the file
is missing you get `config overrides: ... not found (expected "resource/file.lua")`; a Lua error prints
`config overrides from ... failed: <error>`: a runtime error stops the file at that line (what ran before
it stays applied), a syntax error skips the whole file.

How it works: `server/overrides.lua` runs on the server after `config.lua`, executes your file against the
same `Config` table, and then `server/config_sync.lua` sends the settings the client needs to every player
through a global state bag. So one server-side file changes both sides.

What can and can't be overridden:

| Setting | Works in the overrides file? |
|---|---|
| Server-only settings (money accounts, prices, rating, tariffs, robbery, bonuses, retention...) | Yes |
| Client settings: `Currency`, `Job`, `AppName`, `Tablet`, `UIDefaults`, `OrderKey`, `Rides`, `Line`, `Pickup`, `Ride`, `Meter`, `Depots`, `Robbery`, `Leaderboard`, `Events`, `Tariffs`, `PassengerModels`, `PassengerSets`, `Phone` | Yes, they are synced to clients |
| `Framework`, `Locale`, `Notify`, `TextUI`, `Target`, `Fuel`, `Keys`, `GiveKeys`, `Inventory`, `Debug` | **No** - set them in `config.lua`. They are picked once when the resource loads; the console warns `Config.X only changes the server side...` if you change them here |
| Functions (`GetVehicleInfo`, `GetGameHour`) | Yes, they run on the server only |
| `GiveKeys` (a client function) | No, functions aren't sent to clients |

Things to know:

- **Players can read what is synced.** Everything in the client keys above reaches every client. Don't put
  secrets (webhooks, tokens) into those tables.
- **Key bindings and commands** (`Tablet.key`, `OrderKey`, `Rides.acceptKey`, `Rides.declineKey`,
  `Rides.command`) are registered when the client script loads. An override reaches them only if the
  server's config is already there at that moment, which is the usual case. GTA also remembers a key once a
  player has it bound: changing the default later doesn't move existing players.
- Lists in client keys are replaced as a whole on the client (e.g. a shorter `Rides.places`).

### Other convars

| Convar | Example | What it does |
|---|---|---|
| `rplab_taxi_overrides` | `set rplab_taxi_overrides "my-config/rplab-taxi.lua"` | Path of the overrides file (above) |
| `rplab_taxi_app_name` | `setr rplab_taxi_app_name "My Taxi"` | Name on the tablet and in the phone app (`Config.AppName`) |
| `rplab:debug` | `setr rplab:debug 1` | Turns on `Config.Debug`: extra console output and the `/taxidebug` command |
| `ox:locale` | `setr ox:locale "de"` | Language when `Config.Locale = 'auto'`, see [Localization](localization.md) |
| `UseTarget` | `setr UseTarget false` | QBCore convention: with `Config.Target = 'auto'` it disables target and uses "walk up and press E" |

Use `setr` (replicated) for convars the client reads (`rplab:debug`, `ox:locale`, `UseTarget`).

### Startup checks

On start the server checks a few values and fixes the ones that would break something, with a warning in
the console:

- `PayoutAccount`, `TariffFeeAccount`, `Depots.account` must be `'cash'` or `'bank'` (`'money'` is accepted
  for ESX). Anything else becomes `'bank'`.
- Numbers such as `Pickup.nearestCount`, `Rides.offerSeconds`, `Line.retryDelay`, `Search.*`,
  `Rating.window`, `Meter.maxRouteFactor` that are not a number get the stock value; values below a floor
  get the floor (for example `Rides.offerSeconds` at least 3, `Line.retryDelay` at least 1000).
- `Hurry.mphMax` / `Cautious.mphMax` below `mphMin` become `mphMin`; `Search.spread` above 1 becomes 1;
  `Meter.vehicleBonus.maxPrice` not above `midPrice` becomes `midPrice + 1`.
- A tariff without an `id`, with a repeated `id`, or without a number in `multiplier`, `fee`, `minRating`,
  `minCondition` or `maxPayout` is left out with an error. A first tariff with `fee > 0` or `minRating > 0`
  gets a warning.

### The Balance page (live settings)

Admins have a **Balance** page in the tablet / phone app (see [Admin guide](admin-guide.md)). It changes a
few balance numbers without a restart:

| Group | Values |
|---|---|
| Time of day | `TimeOfDay.enabled`; for every period: `from`, `to` (0-23), `multiplier` (0.1-5) |
| Line streak | `LineStreak.enabled`; for every step: `trips` (1-1000), `bonus` (0-100%) |
| Groups | `Groups.enabled`; `Groups.nextLeg.min`, `max`, `minAbsolute` (0-10000 m) |
| Group chances | `groupChances.two` / `three` of every tariff (0-100%), except tariffs with `doorRitual = true` |

Rules:

- Saved values go to the `rplab_taxi_settings` table and **win over `config.lua` and the overrides file**.
  The config (with overrides) only gives the defaults shown on the page.
- A value saved equal to the config value is removed from the database, so it follows the config again.
- The page only edits values. Periods, steps and tariffs themselves (their ids and how many there are) stay
  in the config. Values are stored by period `id`, step number and tariff `id`: rename one and its stored
  value is no longer used.
- Checks across values: a period's `from` can't equal its `to`; `minAbsolute <= min <= max`; `two + three`
  can't exceed 100% for a tariff. If the stored set breaks one of these after you changed the config, the
  whole stored set is ignored on start (`balance settings from the database are not used`) and the config
  values apply.

---

## General

| Option | Default | Description |
|---|---|---|
| `Config.Debug` | `GetConvarInt('rplab:debug', 0) == 1` | Extra console output and the `/taxidebug` command. Turn on with `setr rplab:debug 1` |
| `Config.Locale` | `'auto'` | Language code, or `'auto'` to follow `ox:locale`. See [Localization](localization.md) |

## Integrations

Which framework and third-party resources to use. With `'auto'` the resource checks what is running when
it loads. Details per resource are in [Integrations](integrations.md). All of these are read once on load:
set them in `config.lua`, not in the overrides file.

| Option | Default | Description |
|---|---|---|
| `Config.Framework` | `'auto'` | `'qb'`, `'qbx'` or `'esx'`. `'auto'` checks `qbx_core`, then `qb-core`, then `es_extended` |
| `Config.Notify` | `'auto'` | `'framework'` or `'ox'`. `'auto'` and `'framework'` both use the framework notification when the bridge has one (QBCore; ESX when `esx_notify` runs), otherwise ox_lib. Qbox always uses ox_lib |
| `Config.TextUI` | `'auto'` | `'framework'` or `'ox'`. Same logic: QBCore DrawText; ESX when `esx_textui` runs; otherwise ox_lib |
| `Config.Target` | `'auto'` | `'ox_target'`, `'qb-target'` or `'none'` (walk up and press E). `'auto'` takes the first running of `ox_target`, `qb-target`; with `setr UseTarget false` it uses `'none'` |
| `Config.Fuel` | `'auto'` | `'ox_fuel'`, `'cdn-fuel'`, `'ps-fuel'`, `'lj-fuel'`, `'qb-fuel'`, `'LegacyFuel'` or `'none'`. `'auto'` takes the first running one in this order; none running = `'none'` |
| `Config.Keys` | `'auto'` | `'qbx_vehiclekeys'`, `'qb-vehiclekeys'`, `'wasabi_carlock'`, `'qs-vehiclekeys'`, `'mk_vehiclekeys'`, `'custom'` or `'none'`. `'auto'` takes the first running one in this order |
| `Config.GiveKeys` | `nil` | With `Config.Keys = 'custom'`: a client function `function(vehicle, plate) ... end` that gives keys for a rented cab |
| `Config.Inventory` | `'auto'` | `'ox_inventory'` or `'framework'` (qb-inventory, ps-inventory, lj-inventory...). `'auto'` uses ox_inventory when it runs |

```lua
Config.Keys = 'custom'
Config.GiveKeys = function(vehicle, plate) exports.my_keys:Give(plate) end
```

## Admin rights and job

| Option | Default | Description |
|---|---|---|
| `Config.AdminAce` | `'rplab.taxi.admin'` | ACE that gives taxi admin rights (point requests, tariff vehicle lists, depots, constructor, Balance). Admin is also anyone with the framework admin permission (QBCore/Qbox `god` / `admin`, ESX admin groups) or the `command` ACE |
| `Config.Job.name` | `'taxi'` | Job name of taxi drivers. Taking orders needs this job and being on duty |

```cfg
add_ace group.moderator rplab.taxi.admin allow
```

## Money

| Option | Default | Description |
|---|---|---|
| `Config.Currency` | `'$'` | Symbol put in front of amounts in notifications, menus and the tablet. Display only |
| `Config.PayoutAccount` | `'cash'` | Where NPC trip money goes: `'cash'` or `'bank'` |
| `Config.TariffFeeAccount` | `'bank'` | Where tariff fees are taken from |

Player rides are paid the way the passenger chooses (cash or card) and don't use `PayoutAccount`.

## Taxi depots

An operator NPC rents out cabs. Taking a cab starts the shift; returning it ends it. Depots, their spawn
spots and their terms are edited by admins in the tablet and stored in the database; the values here are
the model, the defaults for new depots and the depot created on a fresh install.

Rent is prepaid: the first period at pickup, then one more at the start of every next period of the
driver's **online** time (offline time isn't counted). If the driver can't pay a period, it comes out of the
deposit; if the deposit is too small, the cab is seized after `graceMinutes` and the deposit is kept. The
deposit comes back on return whatever shape the cab is in. A driver who reports the cab as lost stops the
rent and loses the deposit. Commission is a share of every trip fare made in a rented cab (not of the tip).

| Option | Default | Description |
|---|---|---|
| `Config.Depots.model` | `'taxi'` | Model of rented cabs. Rented cabs only work on the base (first) tariff |
| `Config.Depots.platePrefix` | `'TAXI'` | Plate = prefix (cut to 4 characters) + rental number as 4 digits, e.g. `TAXI0042` |
| `Config.Depots.pedModel` | `'s_m_m_gentransport'` | Operator ped model |
| `Config.Depots.account` | `'bank'` | Account rent and deposit are taken from and the deposit returns to |
| `Config.Depots.graceMinutes` | `5` | Minutes before seizure when neither money nor deposit covers a period |
| `Config.Depots.returnRadius` | `40.0` | Max distance of the cab from the operator to hand it back (m) |
| `Config.Depots.spotRadius` | `3.0` | A spawn spot counts as taken if a vehicle stands this close (m) |
| `Config.Depots.blip.sprite` | `198` | Depot blip sprite |
| `Config.Depots.blip.color` | `5` | Depot blip colour |
| `Config.Depots.blip.scale` | `0.7` | Depot blip scale |
| `Config.Depots.defaults.percent` | `10` | Commission of a new depot, percent of the fare |
| `Config.Depots.defaults.price` | `500` | Rent per period of a new depot |
| `Config.Depots.defaults.periodMinutes` | `60` | Rent period, minutes of online time |
| `Config.Depots.defaults.depositEnabled` | `true` | Whether a new depot takes a deposit |
| `Config.Depots.defaults.deposit` | `2000` | Deposit amount |
| `Config.Depots.seed` | table, see below | Depot created when the depots table is empty (first start). `false`: create none |

`defaults` only apply to depots created later; existing depots keep the terms admins set for them.

```lua
seed = {
    name = 'Downtown Cab Co.',
    ped = vec4(899.89, -177.56, 72.85, 240.94), -- z of the feet: player coords - 1.0
    spots = {                                   -- cab spawn spots
        vec4(908.38, -183.07, 74.2, 61.6),
        vec4(906.78, -186.19, 74.01, 52.43),
        vec4(905.21, -188.99, 73.79, 54.45),
        vec4(903.35, -191.95, 73.79, 51.18),
    },
},
```

## Vehicles

Tariffs and the per-mile bonus depend on a vehicle's catalog price and category. By default they come from
the framework catalog (QBCore/Qbox shared vehicles, the ESX `vehicles` table).

| Option | Default | Description |
|---|---|---|
| `Config.VehiclePrices` | `{}` | Per-model entries on top of the catalog: `['sultan'] = { price = 45000, category = 'sports' }` (`label` is accepted too). For models the catalog lacks or prices wrongly |
| `Config.GetVehicleInfo` | `nil` | Server function `function(model) return { price = ..., category = ..., label = ... } end`. Fields it returns win over `VehiclePrices` and the catalog; return `nil` to keep them |
| `Config.AllowPersonalVehicles` | `true` | `false`: only rented depot cabs can take orders. Any car of `Config.Depots.model` then counts as a company cab |
| `Config.AllowUnownedVehicles` | `true` | `true`: any car works (stolen, borrowed, spawned; the bonus goes by its price). `false`: depot cabs and cars the driver owns in `player_vehicles` / `owned_vehicles`. A garage with its own table needs `Bridge.IsOwnedVehicle` (see [Developer API](developer-api.md)) |
| `Config.GetGameHour` | `nil` | Server function returning the in-game hour (night bonus, robbery chance). `nil`: the hour reported by the driver's client |

Priority for price/category: `GetVehicleInfo` > `VehiclePrices` > framework catalog. A vehicle nothing
knows has price 0: no per-mile bonus and it fails `priceFloor` checks, so it only works on the base tariff
(or a tariff whose list includes it).

```lua
Config.GetGameHour = function() return GlobalState.currentTime.hour end
```

## Pickup points

Admins add and remove points directly; drivers propose new ones and complain about bad ones.

| Option | Default | Description |
|---|---|---|
| `Config.Points.minSpacing` | `60.0` | A new point can't be closer than this to an existing one (m) |
| `Config.Points.standRadius` | `15.0` | Radius of "the point I'm standing on" for removal and complaints (m) |
| `Config.Points.reasons` | `{ 'hard_to_reach', 'passenger_stuck', 'bad_place', 'other' }` | Complaint reasons. Each needs a locale key `support.reason_<id>` |

## Tablet and UI

| Option | Default | Description |
|---|---|---|
| `Config.AppName` | `GetConvar('rplab_taxi_app_name', 'TAXI')` | Name on the tablet and in the phone app |
| `Config.Tablet.enabled` | `true` | `false`: `/taxi` opens ox_lib context menus instead (line, cancel, meter, tariffs, rating, point markers). The key and the phone app still open the tablet. Rewards, events, leaderboard, receipts, point requests, player rides and admin pages exist in the tablet only |
| `Config.Tablet.key` | `'F6'` | Default key for the tablet. Players can rebind it in GTA settings |
| `Config.Tablet.prop` | `true` | Tablet prop and animation while open on foot |
| `Config.Tablet.chartDays` | `14` | Days on the earnings chart |
| `Config.Tablet.item` | `nil` | Inventory item that opens the tablet when used, e.g. `'taxi_tablet'` (see [Installation](installation.md)). `nil`: no item |
| `Config.Tablet.itemRequired` | `false` | `true`: drivers need the item for `/taxi` and the key too. "Call a taxi", the phone app and admins don't |

## Phone

The app registers itself in lb-phone and qs-smartphone-pro. Other iframe phones show the page from
`exports['rplab-taxi']:PhoneAppUrl()`; see [Integrations](integrations.md).

| Option | Default | Description |
|---|---|---|
| `Config.Phone.adapter` | `'auto'` | `'auto'` (first started of `lb-phone`, `qs-smartphone-pro`), `'lb'`, `'qs'`, or `false` (no app) |
| `Config.Phone.resource` | `nil` | Name of a renamed phone resource. Used only together with `adapter = 'lb'` or `'qs'` |

## Leaderboard

A page of the tablet / phone app open to everyone, drivers or not.

| Option | Default | Description |
|---|---|---|
| `Config.Leaderboard.enabled` | `true` | Show the page |
| `Config.Leaderboard.refreshMinutes` | `60` | The board is a snapshot rebuilt this often (minimum 1) |
| `Config.Leaderboard.minTrips` | `1` | Completed trips needed to appear |
| `Config.Leaderboard.listLimit` | `200` | Rows sent to the list (most trips first). Places are global; a driver below the limit still sees their own row |
| `Config.Leaderboard.ratingWindows` | `{ 50, 200, 1000 }` | "Best rating" categories: average of the last N ratings; a driver needs at least N ratings |

## Retention

Old records are deleted on start and then once a day.

| Option | Default | Description |
|---|---|---|
| `Config.Retention.days` | `180` | Days to keep closed rentals, claimed / declined rewards, reviewed point reports, tariff history, closed complaints, task progress of cancelled events. `0` = forever; any other value is raised to at least 100 |
| `Config.Retention.tripsDays` | `0` | Days to keep trips. `0` = forever (default). Leaderboard totals, "all time" in the tablet and task progress are counted from trips, so turning this on makes them "the last N days". Ratings are never deleted |

## UI defaults

Starting values of each player's UI settings. Players change them in the tablet; the result is stored on
their client (KVP).

| Option | Default | Description |
|---|---|---|
| `Config.UIDefaults.tablet.scale` | `1.0` | Tablet size |
| `Config.UIDefaults.meter.view` | `'full'` | Meter view: `'full'` or `'compact'` |
| `Config.UIDefaults.meter.scale` | `1.0` | Meter size |
| `Config.UIDefaults.meter.x` | `98.5` | Position of the meter's bottom-right corner, % of screen width |
| `Config.UIDefaults.meter.y` | `74.0` | Position of the meter's bottom-right corner, % of screen height |

## Orders

| Option | Default | Description |
|---|---|---|
| `Config.OrderKey` | `false` | Hotkey that toggles the line, e.g. `'J'`. `false`: only the tablet / phone button. On the line a new search starts after every finished order |

## Player rides

A player calls a cab in the app (or with the command); a driver on the line accepts it. See the
[Player guide](player-guide.md).

| Option | Default | Description |
|---|---|---|
| `Config.Rides.enabled` | `true` | Player rides on/off |
| `Config.Rides.offerSeconds` | `12` | Seconds a driver has to accept an offer (minimum 3) |
| `Config.Rides.rebuildSeconds` | `30` | The list of candidate drivers is rebuilt this often; drivers already asked are not asked again |
| `Config.Rides.retryPauseSeconds` | `30` | Everyone declined: wait this long, then ask everyone again |
| `Config.Rides.freeCancelSeconds` | `30` | The passenger can cancel for free this long after a driver accepted |
| `Config.Rides.acceptedMinutes` | `10` | The driver accepted but didn't pick the passenger up in this time: the ride goes to the next driver |
| `Config.Rides.cancelFee` | `500` | Paid by the passenger to the driver for a cancel after `freeCancelSeconds` (from the payment account chosen for the ride only; partial if it holds less). `0`: no fee |
| `Config.Rides.farFromPickup` | `50.0` | The app asks to confirm a pickup point farther than this from the player (m) |
| `Config.Rides.finishRadius` | `50.0` | The driver can finish the ride within this distance of the destination (m) |
| `Config.Rides.trackSeconds` | `3` | How often the passenger sees the driver's distance updated |
| `Config.Rides.blipDistance` | `1000.0` | Closer than this the driver appears on the passenger's minimap (m) |
| `Config.Rides.driverAwaySeconds` | `60` | The driver left the wheel during the ride: the ride ends after this |
| `Config.Rides.ejectedSeconds` | `60` | The passenger was thrown out: time to get back in |
| `Config.Rides.settleSeconds` | `60` | Passenger can't pay the full fare: the driver's time to decide (then what there is is taken) |
| `Config.Rides.killedCompensation` | `1000` | "Died through the driver's fault" complaint: amount an admin may pay the passenger (to bank, from nowhere). `0` = no compensation button |
| `Config.Rides.routeFallbackFactor` | `1.3` | If the road length can't be measured: straight distance x this |
| `Config.Rides.tipPercents` | `{ 0, 5, 10, 15 }` | Tip options the passenger can pick, percent |
| `Config.Rides.commentMax` | `300` | Max length of the passenger's comment |
| `Config.Rides.command` | `'taxicall'` | Command that opens "Call a taxi" without a phone. `false`: phone app only |
| `Config.Rides.acceptKey` | `'Y'` | Driver's default key to accept an offer (rebindable in GTA settings) |
| `Config.Rides.declineKey` | `false` | Driver's default key to decline at once. `false`: unbound (an offer not accepted in time is declined) |
| `Config.Rides.places` | 9 entries, see below | Quick destinations in the app |

Each place is `{ key = '<key>', coords = vec3(...) }` with the name from locale `rides.place_<key>`, or
`{ label = 'Text', coords = vec3(...) }` with a plain name. Default keys: `legion`, `airport`, `hospital`,
`police`, `pier`, `beach`, `observatory`, `sandy`, `paleto`.

Player ride fare = `(miles x price per mile + startingPrice) x tariff multiplier`, where miles are the
measured road length kept between the straight distance and straight x `Meter.maxRouteFactor`. Player rides
are not capped by `maxPayout` and get no time-of-day or streak bonus.

## Line

| Option | Default | Description |
|---|---|---|
| `Config.Line.nextOrderDelay` | `3000` | Milliseconds after a finished or cancelled order before the next search |
| `Config.Line.retryDelay` | `15000` | Milliseconds between searches when there are no clients around (minimum 1000) |
| `Config.Line.npcOrders` | `true` | `false`: no NPC clients; drivers on the line only get player rides |

## Search

How long a driver waits for an NPC client. The upper bound is `baseSeconds + perTenthSeconds x` (tenths of
rating below 5.0); the lower bound is `upper x (1 - spread)`; the wait is random between them. With the
defaults a 5.0 driver waits 2.5-5 s, a 4.0 driver 12.5-25 s.

| Option | Default | Description |
|---|---|---|
| `Config.Search.baseSeconds` | `5` | Base upper bound, seconds |
| `Config.Search.perTenthSeconds` | `2` | Seconds added per 0.1 of rating below 5.0 |
| `Config.Search.spread` | `0.5` | Share of the upper bound the wait may be shorter (0..1) |

## Pickup

| Option | Default | Description |
|---|---|---|
| `Config.Pickup.searchRadius` | `1000.0` | Pickup points farther than this from the driver are ignored (m) |
| `Config.Pickup.minDistance` | `150.0` | Points closer than this are used only when nothing farther is found (m) |
| `Config.Pickup.nearestCount` | `6` | A point is picked at random among this many nearest ones |
| `Config.Pickup.markerDistance` | `25.0` | Distance at which the pickup marker is drawn (m) |
| `Config.Pickup.interactDistance` | `20.0` | Distance at which the client can be picked up (m) |
| `Config.Pickup.expireMinutes` | `10` | A client nobody picks up in this time leaves and the point is freed |

## Delivery bands

Drop-off distance from the pickup point, straight line, meters. A band is picked by weight; if it has no
points, the nearest band with points is used. `max = nil` means no upper limit.

| Option | Default | Description |
|---|---|---|
| `Config.DeliveryBands[n].min` | - | Lower bound (m), inclusive |
| `Config.DeliveryBands[n].max` | - | Upper bound (m), exclusive; `nil` = none |
| `Config.DeliveryBands[n].weight` | - | Relative weight |

```lua
Config.DeliveryBands = {
    { min = 800, max = 1600, weight = 25 },
    { min = 1600, max = 3200, weight = 40 },
    { min = 3200, max = 6000, weight = 25 },
    { min = 6000, max = nil, weight = 10 },
}
```

## Meter

Distances are always in miles (1 mile = 1609.34 m), whatever the language.

| Option | Default | Description |
|---|---|---|
| `Config.Meter.pricePerMile` | `100.0` | Base price per mile |
| `Config.Meter.startingPrice` | `0` | Added once to every fare |
| `Config.Meter.vehicleBonus.midPrice` | `100000` | Vehicle price at which the bonus reaches `midBonus` |
| `Config.Meter.vehicleBonus.midBonus` | `200` | Extra price per mile at `midPrice` |
| `Config.Meter.vehicleBonus.maxPrice` | `1000000` | Vehicle price at which the bonus reaches `maxBonus` (more expensive cars get the same) |
| `Config.Meter.vehicleBonus.maxBonus` | `400` | Extra price per mile at `maxPrice` and above |
| `Config.Meter.maxRouteFactor` | `2.0` | Server check: paid miles can't exceed the straight pickup-to-drop-off distance x this (minimum 1) |

The bonus grows linearly: 0 to `midBonus` between price 0 and `midPrice`, then to `maxBonus` at
`maxPrice`. Depot cabs get no bonus. Example with defaults: a car priced 50 000 earns 100 + 100 = 200 per
mile; one priced 550 000 earns 100 + 300 = 400.

## Ride

| Option | Default | Description |
|---|---|---|
| `Config.Ride.minVehicleHealth` | `300` | Entity health (0..1000) below which the trip fails as a wrecked car. Keep it well below the lowest tariff `minCondition` x 1000 |
| `Config.Ride.stuckCheckMs` | `3000` | How often a boarding passenger is checked for being stuck (re-tasked, then teleported to the door), ms |
| `Config.Ride.pedLeaveDeleteMs` | `60000` | A passenger who got out is deleted after this, ms |

## Driver rating

Each NPC trip starts at 5.0 and loses points for collisions (tariff `crashPenalties`), body damage,
lateness, speeding with a cautious passenger and random pickiness. The driver's rating is the average of the
last `window` trip ratings (5.0 with none). When it falls below a bought tariff's `minRating`, that tariff
is lost and has to be bought again.

| Option | Default | Description |
|---|---|---|
| `Config.Rating.window` | `50` | Number of last trip ratings averaged |
| `Config.Rating.pickinessChance` | `0.10` | Chance a passenger takes off a random 0.01-1.00 |
| `Config.Rating.damageDivisor` | `250` | Damage penalty = body health lost on the trip / this, max 1.0. 250 = -1.0 for 250 points of body damage |
| `Config.Rating.tip.minRating` | `3.0` | No tip below this trip rating |
| `Config.Rating.tip.maxPercent` | `12` | Tip percent at a 5.0 trip; grows linearly from 0 at `minRating` |
| `Config.Rating.tip.spreadPercent` | `2` | Random +/- percent added to the tip |

No tip either if a cautious passenger caught the driver speeding.

## Tariffs

Order matters. The **first** tariff is the base one: free, never lost, the only one for depot cabs, the
fallback. Keep `fee = 0` and `minRating = 0` there. A tariff is bought once (fee from
`TariffFeeAccount`) and stays unlocked until the rating drops below its `minRating`. Before every order the
active tariff is picked by the car: the one the driver chose if the car fits, otherwise the highest unlocked
one that fits, counted from the end of the list.

Fields of a tariff:

| Field | Description |
|---|---|
| `id` | Unique id. Name from locale `tariff.<id>`, description `tariff.<id>_perk` |
| `minRating` | Rating needed to buy and keep it |
| `minCondition` | Minimum vehicle condition 0..1 (worst of entity, body and engine health / 1000) to take an order |
| `fee` | One-time price |
| `multiplier` | Fare multiplier |
| `maxPayout` | Cap on an NPC trip fare (after the hurry bonus). Time-of-day and streak bonuses and the tip come on top |
| `priceFloor` | Minimum vehicle catalog price. Optional |
| `listOnly` | `true`: only vehicles in the tariff's list qualify (price doesn't matter). Optional |
| `categories` | Catalog categories whose vehicles join the list automatically (cheaper than `priceFloor` are skipped). Optional |
| `groupChances` | `{ two = ..., three = ... }`: chance of a 2- or 3-passenger group. Optional, editable on the Balance page |
| `seatTimeout` | Seconds the passenger has to get in |
| `doorRitual` | `true`: the driver must get out and open a passenger door; one passenger only, no groups |
| `crashPenalties` | Rating loss by number of collisions: entry N is the total loss for N collisions (not added up). A collision past the end of the list fails the trip. `{}` = the first collision fails it |
| `freeCancels` | Free cancels per `Config.FreeCancelWindowMinutes` of on-duty time |
| `robbery` | Multiplier of the robbery chance (with `Robbery.tariffMultipliers`) |
| `passengers` | Name of a set in `Config.PassengerSets` instead of `Config.PassengerModels`. Optional |

A vehicle in a tariff's list (added by admins in the tablet, or by `categories`) always qualifies. Otherwise
it qualifies unless the tariff is `listOnly` or the car is cheaper than `priceFloor`. Depot cabs only
qualify for the base tariff.

Defaults:

| `id` | `minRating` | `minCondition` | `fee` | `multiplier` | `maxPayout` | `priceFloor` | `seatTimeout` | `doorRitual` | `crashPenalties` | `freeCancels` | `robbery` | `groupChances` | Other |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `economy` | 0 | 0.75 | 0 | 1.0 | 5000 | - | 20 | false | `{ 1, 3 }` | 5 | 1.0 | 0.15 / 0.05 | |
| `comfort` | 3.5 | 0.80 | 3000 | 1.5 | 7500 | 30000 | 20 | false | `{ 1, 3 }` | 3 | 0.75 | 0.15 / 0.05 | |
| `comfort_plus` | 4.0 | 0.85 | 5000 | 2.0 | 10000 | 50000 | 20 | false | `{ 3 }` | 2 | 0.5 | 0.15 / 0.05 | |
| `business` | 4.5 | 0.95 | 10000 | 3.0 | 15000 | 100000 | 30 | true | `{}` | 1 | 0.3 | - | `listOnly = true`, `categories = { 'executive' }`, `passengers = 'business'` |

`'executive'` exists only in some vehicle catalogs; without it admins fill the business list in the tablet.

## Robbery

A client may rob the driver of valuables the driver carries. The roll happens before boarding, for
single-passenger orders only (groups are never robbed). Two kinds, picked by `modes` weights:

- `boarding`: the client threatens the driver at the pickup and demands the valuable;
- `exit`: the client rides to the drop-off, snatches it and runs. Killed, the robber drops the loot to pick
  up. The trip gives no fare and no rating.

Chance calculation:

1. Per valuable. Item: `chance` + `perExtra` for every unit above one, capped by `max`. Cash (the `cash`
   account): `chance` at `minAmount` + `perStep` for every full `step` above `minAmount`, capped by `max`.
2. All carried valuables combine as independent chances: `1 - (1 - c1) x (1 - c2) x ...`
3. x `chanceMultiplier`, x tariff `robbery` (if `tariffMultipliers`), x `night.multiplier` (if night is
   enabled and it's night in game), capped by `maxChance`.

| Option | Default | Description |
|---|---|---|
| `Config.Robbery.enabled` | `true` | Robberies on/off |
| `Config.Robbery.modes.boarding` | `30` | Weight of the boarding kind |
| `Config.Robbery.modes.exit` | `70` | Weight of the exit kind |
| `Config.Robbery.chanceMultiplier` | `1.0` | Global multiplier of every chance |
| `Config.Robbery.maxChance` | `0.25` | The final chance never exceeds this |
| `Config.Robbery.tariffMultipliers` | `true` | Apply each tariff's `robbery` multiplier |
| `Config.Robbery.night.enabled` | `true` | Apply the night multiplier |
| `Config.Robbery.night.from` | `22` | Night start, in-game hour (inclusive) |
| `Config.Robbery.night.to` | `5` | Night end, in-game hour (exclusive) |
| `Config.Robbery.night.multiplier` | `1.5` | Night multiplier |
| `Config.Robbery.cooldownMinutes` | `20` | No new robbery of the same driver for this long |
| `Config.Robbery.clearWanted` | `true` | Wanted stars from fighting the robber are cleared. Set `false` on servers with police |
| `Config.Robbery.decisionSec` | `10` | Seconds to hand the valuable over (boarding) |
| `Config.Robbery.valuables` | one cash entry, see below | What can be taken |
| `Config.Robbery.weapons` | see below | What the robber holds, by weight; `weapon = false` = unarmed |
| `Config.Robbery.accuracy` | `35` | Robber ped accuracy |
| `Config.Robbery.releaseAfterSec` | `180` | The robber is let go after this (also on death for boarding, or when far away). A dropped loot stays on the body until this runs out |
| `Config.Robbery.releaseDistance` | `150.0` | Distance at which the robber is let go (m) |

`take`: for an item, units taken (number) or `'all'`; for cash, the share of the cash (0..1).

```lua
valuables = {
    { cash = true, minAmount = 1000, chance = 0.003, step = 5000, perStep = 0.001, max = 0.01, take = 0.25 },
    -- { item = 'cryptostick', chance = 0.02, perExtra = 0.01, max = 0.15, take = 1 },
},
weapons = {
    { weapon = 'WEAPON_PISTOL', weight = 50 },
    { weapon = 'WEAPON_KNIFE', weight = 25 },
    { weapon = false, weight = 25 },
},
```

With the defaults a driver carrying 11 000 cash has a 0.5% chance per economy order (0.75% at night).

## Trip rewards

Items a driver may get after a completed NPC trip, each rolled on its own. Empty by default because item
names differ between servers; the item must exist in your inventory.

| Option | Default | Description |
|---|---|---|
| `Config.TripRewards` | `{}` | List of `{ item = '<name>', chance = 0..1, count = n }` (`count` defaults to 1) |

## Hurried passengers

A hurried passenger gets a timer from the road distance at a pace rolled between `mphMin` and `mphMax` in
`mphStep` steps. The pace in mph is also the percent: on time the fare gets `+pace%`; late it loses `pace%`
and the trip rating loses `latePenalty`.

| Option | Default | Description |
|---|---|---|
| `Config.Hurry.chance` | `0.15` | Chance a passenger is in a hurry |
| `Config.Hurry.mphMin` | `30` | Slowest pace, mph |
| `Config.Hurry.mphMax` | `60` | Fastest pace, mph |
| `Config.Hurry.mphStep` | `2` | Step of the rolled pace |
| `Config.Hurry.latePenalty` | `3.0` | Rating lost when late |

## Cautious passengers

A cautious passenger asks not to go faster than a rolled speed limit and complains above it (locale phrases
`ride.cautious_1`, `_2`... up to the first missing one). Every `graceSeconds` spent above it is one
speeding: the trip gives no tip and loses `ratingPenalty`, at most `maxPenalties` times. The trip never
fails for speeding. Never rolled for a hurried passenger.

| Option | Default | Description |
|---|---|---|
| `Config.Cautious.chance` | `0.15` | Chance a passenger is cautious |
| `Config.Cautious.mphMin` | `40` | Lowest limit, mph |
| `Config.Cautious.mphMax` | `60` | Highest limit, mph |
| `Config.Cautious.mphStep` | `5` | Step of the rolled limit |
| `Config.Cautious.graceSeconds` | `5` | Seconds above the limit that count as one speeding |
| `Config.Cautious.ratingPenalty` | `0.5` | Rating lost per speeding |
| `Config.Cautious.maxPenalties` | `2` | Max number of speedings that cost rating |

## Groups

2-3 passengers at one pickup point, driven one after another; each is a separate trip with its own meter
and rating. Chances are per tariff (`groupChances`). The size never exceeds the free passenger seats the car
had when the order was given; coming to the pickup without enough seats fails the order with a 0 from every
passenger. Editable on the Balance page.

| Option | Default | Description |
|---|---|---|
| `Config.Groups.enabled` | `true` | Groups on/off |
| `Config.Groups.nextLeg.min` | `500` | Next drop-off at least this far from the previous one (m) |
| `Config.Groups.nextLeg.max` | `1000` | ...and at most this far (m) |
| `Config.Groups.nextLeg.minAbsolute` | `150` | If nothing is found from `min` up, the farthest point closer than `min` but not closer than this (m) |

## Events

Tasks and challenges built by admins in the tablet (Constructor). Rewards go to the player's inbox. See
[Admin guide](admin-guide.md).

| Option | Default | Description |
|---|---|---|
| `Config.Events.enabled` | `true` | Events on/off |
| `Config.Events.maxActiveTasks` | `20` | Max active tasks at once |
| `Config.Events.refreshMinutes` | `5` | Challenge boards are snapshots rebuilt this often (starts and ends are caught within 30 s) |
| `Config.Events.templates` | `true` | Add example drafts on the first start. The console command `taxitemplates` adds them again |

## Time of day

Fare multipliers of NPC trips by in-game hour. `from` is inclusive, `to` exclusive; a period may wrap
midnight (22 to 5). The first matching period wins; outside all of them the fare is unchanged. The bonus is
counted from the fare after the tariff `maxPayout` cap and added on top. Names come from locale
`timeofday.<id>`. Editable on the Balance page.

| Option | Default | Description |
|---|---|---|
| `Config.TimeOfDay.enabled` | `true` | Time-of-day bonus on/off |
| `Config.TimeOfDay.periods[n].id` | - | Period id |
| `Config.TimeOfDay.periods[n].from` | - | Start hour (0-23) |
| `Config.TimeOfDay.periods[n].to` | - | End hour (0-23), exclusive |
| `Config.TimeOfDay.periods[n].multiplier` | - | Fare multiplier (1.3 = +30%) |

```lua
periods = {
    { id = 'night', from = 22, to = 5, multiplier = 1.3 },
    { id = 'morning', from = 7, to = 10, multiplier = 1.15 },
    { id = 'evening', from = 17, to = 20, multiplier = 1.15 },
},
```

The hour comes from `Config.GetGameHour` if set, otherwise from the driver's client.

## Line streak

Bonus for NPC trips in a row on the line. Leaving the line, a failed trip or a paid cancel starts over.
Every passenger of a group counts as a trip. From the `trips`-th trip of the streak on, the fare gets
`+bonus`; the highest step reached counts. Counted from the same capped fare as the time-of-day bonus.
Editable on the Balance page.

| Option | Default | Description |
|---|---|---|
| `Config.LineStreak.enabled` | `true` | Streak bonus on/off |
| `Config.LineStreak.steps[n].trips` | - | Trip number from which the step applies |
| `Config.LineStreak.steps[n].bonus` | - | Bonus share (0.05 = +5%) |

```lua
steps = {
    { trips = 3, bonus = 0.05 },
    { trips = 5, bonus = 0.10 },
    { trips = 10, bonus = 0.20 },
},
```

## Free cancels

| Option | Default | Description |
|---|---|---|
| `Config.FreeCancelWindowMinutes` | `60` | Rolling window, in minutes of on-duty time, for the tariff's `freeCancels`. Past the limit, cancelling an order at the pickup counts as a 0 rating and resets the streak |

## Passengers

| Option | Default | Description |
|---|---|---|
| `Config.PassengerModels` | list of 40 ped models | Ped models of NPC passengers |
| `Config.PassengerSets` | `{ business = { ...22 models } }` | Named sets a tariff can use with `passengers = '<name>'` instead of `PassengerModels` |

```lua
Config.PassengerSets = {
    business = { 'a_f_m_bevhills_01', 'a_m_m_business_01', ... },
    vip = { 'a_m_y_bevhills_01', 'a_f_y_bevhills_02' },   -- your own set
}
-- in a tariff: passengers = 'vip'
```

## How an NPC fare adds up

For reference, the order the server computes a completed NPC trip:

1. Meter fare = `miles x (pricePerMile + vehicle bonus) + startingPrice` (miles capped by `maxRouteFactor`).
2. x tariff `multiplier`.
3. Hurried passenger: +/- pace%.
4. Capped by tariff `maxPayout`.
5. + time-of-day bonus + line streak bonus (both from the capped fare).
6. Depot commission (rented cab) comes off this fare.
7. + tip (from the fare in step 5), + reward boosts.

The total goes to `Config.PayoutAccount`.
