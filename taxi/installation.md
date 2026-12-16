# Installation

## Requirements

| What | Notes |
|---|---|
| [ox_lib](https://github.com/overextended/ox_lib) | Required |
| [oxmysql](https://github.com/overextended/oxmysql) | Required. Tables are created through it |
| Framework | QBCore, Qbox (`qbx_core` 1.24+) or ESX Legacy (tested on 1.16) |
| OneSync | On by default on current servers |

Optional resources (target, fuel, keys, inventory, phone) are picked up automatically. See
[Integrations](integrations.md).

## Install

### 1. Add the resource

Put the `rplab-taxi` folder into `resources` and start it **after** the framework, ox_lib and oxmysql:

```cfg
ensure oxmysql
ensure ox_lib
ensure qb-core        # or qbx_core / es_extended
# ... target, inventory, fuel, keys, phone ...
ensure rplab-taxi
```

The framework is detected when the resource loads. If `rplab-taxi` starts before the framework, the console
prints `framework '...' is not supported` and the resource does nothing.

Keeping the folder name `rplab-taxi` is easiest: the ox_inventory item definition (`rplab-taxi.useTablet`) and
calls from other resources (`exports['rplab-taxi']:...`) use it. If you rename the folder, rename it there too.

### 2. Set up the job

The resource works for one job, `taxi` by default. Create it in your framework or point `Config.Job.name` at a
job you already have:

```lua
Config.Job = {
    name = 'taxi',
}
```

**QBCore** — `qb-core/shared/jobs.lua`:

```lua
taxi = {
    label = 'Taxi',
    defaultDuty = false,
    offDutyPay = false,
    grades = {
        ['0'] = { name = 'Driver', payment = 50 },
    },
},
```

**Qbox** — `qbx_core/shared/jobs.lua`:

```lua
taxi = {
    label = 'Taxi',
    defaultDuty = false,
    offDutyPay = false,
    grades = {
        [0] = { name = 'Driver', payment = 50 },
    },
},
```

**ESX** — rows in `jobs` and `job_grades`:

```sql
INSERT INTO jobs (name, label) VALUES ('taxi', 'Taxi');
INSERT INTO job_grades (job_name, grade, name, label, salary, skin_male, skin_female)
VALUES ('taxi', 0, 'driver', 'Driver', 50, '{}', '{}');
```

If `esx_taxijob` (or another taxi job resource) runs on the same job name, stop it or give one of them another
job name.

### 3. Give admin rights

Admins get the tablet sections for points, tariff vehicle lists, depots, complaints and the constructor. A
player is an admin with any of:

- the ACE `rplab.taxi.admin` (`Config.AdminAce`);
- the framework's admin rights: QBCore permission `god` / `admin`, Qbox `group.admin`, ESX group `admin` /
  `superadmin`;
- the ACE `command` (the right to run any command).

To grant it to a group alone:

```cfg
add_ace group.admin rplab.taxi.admin allow
add_ace group.moderator rplab.taxi.admin allow
```

### 4. Start the server

On the first start the resource:

- creates its tables (`rplab_taxi_*`) from `sql/install.sql`. Every statement is `CREATE TABLE IF NOT EXISTS`,
  so you don't need to import anything by hand;
- seeds about 1000 pickup points from `sql/locations.sql` when the points table is empty
  (console: `taxi points seeded from sql/locations.sql`);
- creates one depot, *Downtown Cab Co.*, from `Config.Depots.seed` when there are no depots
  (console: `taxi depot seeded from Config.Depots.seed`). Set `Config.Depots.seed = false` to skip it;
- adds example drafts of tasks to the constructor once per server (`Config.Events.templates`). The server
  console command `taxitemplates` adds them again.

<!-- screenshot: server console after the first start with the seeding lines -->

Join, take the `taxi` job and open the tablet with `/taxi` or F6.

### 5. Optional

- **Phone app.** lb-phone and qs-smartphone-pro get the app automatically. For other phones see
  [Integrations → Phones](integrations.md#phones). The app name comes from a convar:

  ```cfg
  setr rplab_taxi_app_name "My Taxi"
  ```

- **Tablet item.** Off by default. Add `taxi_tablet` to your inventory and set
  `Config.Tablet.item = 'taxi_tablet'`. Item definitions are in
  [Integrations → Tablet item](integrations.md#tablet-item).
- **Language.** Follows `setr ox:locale "de"` or `Config.Locale`. See [Localization](localization.md).

## Things to check on your server

| Topic | What to check |
|---|---|
| Vehicle prices | Tariffs and the per-mile bonus use the vehicle price and category from the framework catalog: QBCore/Qbox shared vehicles, or the ESX `vehicles` table. If your dealership keeps prices elsewhere, fill `Config.VehiclePrices` or set `Config.GetVehicleInfo`. Without a price a vehicle only works on the base tariff. |
| Business category | The Business tariff uses `categories = { 'executive' }`, which exists in some catalogs only. Without it admins fill the Business vehicle list in the tablet. |
| Duty | Taking a cab at the depot or going on the line starts the shift; returning the cab ends it. QBCore and Qbox pay salaries on duty only; ESX follows its own salary rules. On ESX without `job.onDuty` drivers are always on duty (the console warns once). |
| `sv_entityLockdown` | Passengers and the tablet prop are created on the client. With `sv_entityLockdown strict` they won't appear. |
| Whose car | By default any car can work, including a stolen one. `Config.AllowUnownedVehicles = false` allows only depot cabs and the driver's own cars (`player_vehicles` / `owned_vehicles`). A garage with its own table needs `Bridge.IsOwnedVehicle` changed in the bridge. `Config.AllowPersonalVehicles = false` allows depot cabs only. |
| In-game hour | The night bonus, time of day bonus and robbery chance go by the client's clock. If a time / weather resource knows the hour on the server, set `Config.GetGameHour`, for example `function() return GlobalState.currentTime.hour end`. |
| Notifications | ox_lib by default. QBCore notifications on QBCore; `esx_notify` on ESX when it runs. `Config.Notify = 'ox'` always uses ox_lib. |
| Item rewards, robbery items | Off by default because item names differ between servers. See [Configuration](configuration.md). |
| Wanted level | `Config.Robbery.clearWanted = true` rolls back stars from fighting a robber. Set it to `false` on servers with police. |
| Old records | `Config.Retention.days` (180) cleans closed rentals, claimed rewards and other history. Trips are kept forever unless you set `Config.Retention.tripsDays`. |

## Updating

1. Stop the server (or the resource).
2. Replace the `rplab-taxi` folder with the new version.
3. Start it. Missing tables, columns and indexes are added on start (console: `added column ...`); existing data
   is kept.

Replacing the folder overwrites `config.lua`. Keep server-side settings in a file of your own and point a convar
at it, so updates don't wipe them:

```cfg
set rplab_taxi_overrides "my-config/rplab-taxi.lua"
```

```lua
-- my-config/rplab-taxi.lua: plain Lua with Config in scope
Config.PayoutAccount = 'bank'
Config.TripRewards = { { item = 'cryptostick', chance = 0.05, count = 1 } }
```

The file can live in any resource; that resource doesn't have to be started. On start the console prints
`config overrides loaded from ...`.

Settings picked once when the resource loads — `Framework`, `Locale`, `Debug` and the integrations (`Target`,
`Keys`, `GiveKeys`, `Fuel`, `Notify`, `TextUI`, `Inventory`) — don't work from the overrides file: set them in
`config.lua` and carry them over by hand. The console warns if the overrides file changes one of them.

Details: [Configuration](configuration.md). If you edited texts in `locales/`, back them up before replacing the
folder ([Localization](localization.md)).
