# Developer API

How other resources talk to `rplab-taxi`, and how to port it to another framework. For setup see
[installation.md](installation.md). For settings see [configuration.md](configuration.md). For the
supported third-party resources see [integrations.md](integrations.md).

These files ship unencrypted: `config.lua`, `locales/*.json`, `bridge/**`, `sql/*.sql`. Everything else
can be escrowed. The names on this page are the stable surface. Server callbacks
(`lib.callback.register('rplab-taxi:server:*')`) and NUI callbacks are internal. They can change
between versions.

## Exports

### Client

| Export | Arguments | Returns | What it does |
|---|---|---|---|
| `useTablet` | none | nothing | Opens the tablet. Opens the ox_lib menus instead when `Config.Tablet.enabled = false`. Same as `/taxi`. Made for an ox_inventory item (`client.export = 'rplab-taxi.useTablet'`). |
| `PhoneAppUrl` | none | `string` | URL of the phone app page: `https://cfx-nui-rplab-taxi/html/index.html?embed=phone`. Load it in an iframe. |
| `AppName` | none | `string` | App name: `Config.AppName`, which defaults to the convar `rplab_taxi_app_name` and then to `'TAXI'`. |

```lua
-- a radial menu entry
exports['rplab-taxi']:useTablet()

-- an iframe phone (qb-phone fork and the like)
local app = {
    name = exports['rplab-taxi']:AppName(),
    url = exports['rplab-taxi']:PhoneAppUrl(),
}
```

`useTablet` has the same access rules as `/taxi`. The player must be a taxi driver or an admin. With
`Config.Tablet.itemRequired = true` the player must also carry `Config.Tablet.item`.

### Server

| Export | Arguments | Returns |
|---|---|---|
| `GetDepots` | none | `{ [depotId] = Depot }` |
| `GetRental` | `identifier: string` (character id: citizenid or ESX identifier) | `Rental` or `nil` |

`Depot`:

| Field | Type | Notes |
|---|---|---|
| `id` | number | |
| `name` | string | |
| `ped` | vector4 | Operator position and heading |
| `percent` | number | Commission on each trip fare, % |
| `price` | number | Rent per period |
| `periodMinutes` | number | Rent period length, in minutes of online time |
| `depositEnabled` | boolean | |
| `deposit` | number | |
| `spots` | `{ { id, coords: vector4 }, ... }` | Cab spawn spots |

`Rental` is the open rental of the character (`state` is not `'closed'`). It is a row of
`rplab_taxi_rentals`:

| Field | Type | Notes |
|---|---|---|
| `id` | number | Rental id |
| `depot_id` | number | |
| `identifier` | string | |
| `plate` | string | Cab plate |
| `state` | string | `'out'`: the cab is in the world. `'stored'`: the cab was removed while the driver was offline or the resource restarted. `'lost'`: the cab disappeared while the driver was online. |
| `price`, `period_minutes`, `percent` | number | Terms at the moment the cab was taken. Later depot edits don't change them. |
| `deposit` | number | Deposit still held |
| `paid_periods`, `paid_total`, `used_seconds` | number | |

A rental loaded from the database may also have `close_reason`, `created_at` and `closed_at`. A rental
created in this session may also have runtime fields such as `entity`. Don't rely on either.

```lua
-- server, inside a thread or event handler: GetRental can query the database on the first call
local depots = exports['rplab-taxi']:GetDepots()
for id, depot in pairs(depots) do
    print(id, depot.name, depot.percent, #depot.spots)
end

local rental = exports['rplab-taxi']:GetRental(citizenid)
if rental and rental.state == 'out' then
    print(('%s drives cab %s from depot %d'):format(citizenid, rental.plate, rental.depot_id))
end
```

## Events

### Client events other resources can trigger

Most of these are registered with `AddEventHandler`, so they are **local**. Only another client script can
fire them with `TriggerEvent`. A server can't reach them with `TriggerClientEvent`. To trigger one from the
server, use `rplab-taxi:client:openMenu` or relay through a net event of your own client script.

| Event | Registered as | Arguments | What it does |
|---|---|---|---|
| `rplab-taxi:client:openMenu` | `RegisterNetEvent` (server can trigger) | none | Same as `/taxi`: opens the tablet, or the menus when the tablet is disabled. The tablet item uses this event. |
| `rplab-taxi:client:openTablet` | `AddEventHandler` (local) | none | Opens the tablet even when `Config.Tablet.enabled = false`. |
| `rplab-taxi:client:toggleLine` | local | none | Goes on or off the line. Going on needs the driver seat. It starts the shift if the driver is off duty. |
| `rplab-taxi:client:startOrder` | local | none | Alias of `toggleLine`. It also **toggles**: if the driver is already on the line, it takes them off. |
| `rplab-taxi:client:cancelOrder` | local | none | Cancels the current order. Fails with a notification while a passenger is aboard or boarding. |
| `rplab-taxi:client:toggleMeter` | local | none | Shows or hides the free meter. Needs a vehicle. Ignored during a player ride. |
| `rplab-taxi:client:runMeter` | local | none | Starts or stops the free meter. The meter must be shown first. |
| `rplab-taxi:client:showRating` | local | none | Notification with the driver's average rating and rating count. |
| `rplab-taxi:client:openTariffs` | local | none | Opens the ox_lib tariff menu (buy or switch tariffs). |
| `rplab-taxi:client:notify` | `RegisterNetEvent` | `message, kind, duration?, caption?` | Shows a notification through the taxi notification bridge. `kind` is `'info' \| 'success' \| 'error' \| 'warning'`. |

```lua
-- client: radial menu
exports['qb-radialmenu']:AddOption({ id = 'taxi_line', title = 'Taxi line', icon = 'taxi',
    type = 'client', event = 'rplab-taxi:client:toggleLine', shouldClose = true })

-- client
TriggerEvent('rplab-taxi:client:toggleMeter')

-- server: only the net event works directly
TriggerClientEvent('rplab-taxi:client:openMenu', src)
```

### Client events rplab-taxi emits

| Event | Arguments | When |
|---|---|---|
| `rplab-taxi:client:tariffChanged` | `tariffId: string` | Sent by the server when the driver's active tariff switches on its own: auto-pick by car, or a reset because the rating dropped. Registered as a net event with an empty handler, so you can listen to it with `AddEventHandler`. |
| `rplab-taxi:client:configSynced` | none | The server's client-side config reached this client (on start, and again after the server config changes). |

The bridge also fires these on the client: `rplab-taxi:client:playerLoaded`, `rplab-taxi:client:playerUnloaded`,
`rplab-taxi:client:jobUpdated` and `rplab-taxi:client:died`. See [Bridge contract](#client-bridge).

### Server events rplab-taxi emits

All are fired with `TriggerEvent`, so they are server-local. Listen with `AddEventHandler`.

| Event | Payload | When |
|---|---|---|
| `rplab-taxi:server:depotIncome` | `depotId, amount, kind, identifier, rentalId` | The depot earned money. `kind` is `'rent'` (a paid period, including the first one at pickup), `'commission'` (the depot's share of a trip fare) or `'deposit'` (a kept deposit when the cab is abandoned or seized). |
| `rplab-taxi:server:depotRentalOpened` | `depotId, rentalId, identifier` | A driver took a cab and it spawned. |
| `rplab-taxi:server:depotRentalClosed` | `depotId, rentalId, identifier, reason` | A rental ended. `reason` is `'returned'`, `'abandoned'`, `'seized'` (rent unpaid after the grace time). A cab that couldn't spawn is closed as `'failed'` in the database without either event. |
| `rplab-taxi:server:robbery` | `src, outcome, taken, valuable` | Robbery progress. See below. |
| `rplab-taxi:server:playerLoaded` | `src` | A character loaded. The bridge fires it. |
| `rplab-taxi:server:playerUnloaded` | `src, identifier` | A character logged out or the player dropped. Fired once. `identifier` is remembered, so it is set even if the framework already forgot the player. |

Robbery `outcome`:

| Outcome | Kind | Meaning |
|---|---|---|
| `'handed'` | boarding | The driver handed the valuable over |
| `'refused'` | boarding | The driver refused (`taken` is `{}`) |
| `'snatched'` | exit | The passenger grabbed the valuable at the drop-off and ran |
| `'recovered'` | exit | The driver killed the robber and picked the loot up |
| `'escaped'` | exit | The robber got away |

`taken` is `{ cash = number }` or `{ item = string, count = number, label = string }`. It is `{}` when
nothing was taken. `valuable` is the matching entry of `Config.Robbery.valuables`, for example
`{ cash = true, take = 0.5 }` or `{ item = 'cryptostick', take = 1, ... }`. `rplab-taxi` gives no
wanted level, so police alerts are up to you:

```lua
AddEventHandler('rplab-taxi:server:depotIncome', function(depotId, amount, kind, identifier, rentalId)
    exports['my-company']:AddToSociety('taxi', amount, ('depot %d: %s'):format(depotId, kind))
end)

AddEventHandler('rplab-taxi:server:robbery', function(src, outcome, taken, valuable)
    if outcome == 'snatched' or outcome == 'handed' then
        local coords = GetEntityCoords(GetPlayerPed(src))
        TriggerEvent('my-dispatch:alert', 'Taxi driver robbed', coords)
    end
end)
```

### Server events other resources can trigger

| Event | Registered as | Arguments | Use |
|---|---|---|---|
| `rplab-taxi:server:playerLoaded` | `AddEventHandler` (server-local) | `src` | A custom framework bridge fires it when a character loads (see below). |

`rplab-taxi:server:setLine` and `rplab-taxi:server:rideDied` are net events used by the resource's own
client. They are not an API.

## Commands and key mappings

All of these are client commands with no ACE restriction unless the table says otherwise. Players can rebind
the keys in GTA Settings > Key Bindings > FiveM.

| Command | Default key | What it does | Who | Controlled by |
|---|---|---|---|---|
| `/taxi` | none | Opens the tablet, or the menus when `Config.Tablet.enabled = false` | Taxi job or admin; item if `Config.Tablet.itemRequired` | `Config.Tablet` |
| `/taxitablet` | `F6` | Toggles the tablet, even with `Config.Tablet.enabled = false` | Same as `/taxi` | `Config.Tablet.key` |
| `/taximenu` | none | ox_lib driver menu: line, cancel, meter, tariffs, rating, points | Taxi job | |
| `/taxiadmin` | none | ox_lib menu for tariff vehicle lists | Anyone can open it; the server checks admin rights for every list and change | `Config.AdminAce` |
| `/taxiorder` | `Config.OrderKey` | Toggles the line. Registered only when `Config.OrderKey` is set (default `false`) | Taxi job | `Config.OrderKey` |
| `/taxicall` | none | Opens "Call a taxi" for passengers. Running it again closes the tablet | Anyone | `Config.Rides.command` (`false` disables it); needs `Config.Rides.enabled` |
| `/taxiaccept` | `Y` | Driver accepts a player ride offer | Driver with an offer | `Config.Rides.acceptKey` |
| `/taxidecline` | unbound | Driver declines the offer at once | Driver with an offer | `Config.Rides.declineKey` |
| `/taxidebug` (server) | none | Shows framework, job, duty and money, and adds a test interaction point | Admin (`Bridge.IsAdmin`) | Only exists with `Config.Debug` / `setr rplab:debug 1` |
| `taxitemplates` (server) | none | Adds the example task and challenge drafts again | Server console only | `Config.Events` |

Admin means the ACE `Config.AdminAce` (`rplab.taxi.admin`), the framework admin group, or the right to run
any command. Details are in [admin-guide.md](admin-guide.md).

Key bindings and command names are read when the resource loads. Changing them in the
`rplab_taxi_overrides` file takes effect only if the server config has already reached the client at that
moment (the usual case). Otherwise, set them in `config.lua`.

## Writing a bridge for another framework

Game code calls `Bridge.*` only. Framework files live in `bridge/server/<fw>.lua` and
`bridge/client/<fw>.lua`. Each file starts with `if Bridge.framework ~= '<fw>' then return end`. The full
contract is the comment at the top of `bridge/shared.lua`. Use `bridge/server/qb.lua` and
`bridge/client/qb.lua` as templates.

### Framework detection (`bridge/shared.lua`)

1. If `Config.Framework` is not `'auto'`, that value is used.
2. Otherwise: `qbx_core` started → `'qbx'` (checked first, because Qbox also answers to `qb-core`);
   `qb-core` → `'qb'`; `es_extended` → `'esx'`.
3. `Bridge.ready = SUPPORTED[Bridge.framework]` with `SUPPORTED = { qb = true, qbx = true, esx = true }`.
   If the result isn't `true`, the console prints `bridge.unsupported_framework` and every client and server
   file returns early.

To add a framework `myfw`:

- add `myfw = true` to `SUPPORTED` in `bridge/shared.lua`, and a detection line in `detectFramework()` if you
  want `'auto'` to find it (or set `Config.Framework = 'myfw'`);
- add `bridge/server/myfw.lua` and `bridge/client/myfw.lua`. The manifest loads them through
  `bridge/server/*.lua` and `bridge/client/*.lua`.

`Bridge.resolve(setting, candidates)` and `Bridge.isStarted(name)` are helpers you can use. `resolve`
returns the setting as is, or for `'auto'` the first started resource from the list, or `'none'`.

### Server bridge

| Function | Returns | Notes |
|---|---|---|
| `Bridge.GetIdentifier(src)` | `string\|nil` | Character id. Also store it: `Bridge._identifiers[src] = identifier`, so the unload event still has it after the framework forgets the player. |
| `Bridge.GetCharacterName(src)` | `string` | Fall back to `GetPlayerName(src)` |
| `Bridge.GetPhoneNumber(src)` | `string\|nil` | Optional. Shown to a player passenger. |
| `Bridge.GetSourceByIdentifier(identifier)` | `number\|nil` | Online source of a character |
| `Bridge.GetCharacterNames(identifiers)` | `{ [identifier] = name }` | Optional. Offline names for the leaderboard; it shows "Driver #N" without them. |
| `Bridge.GetPlayers()` | `number[]` | An **array** of sources with a loaded character |
| `Bridge.GetJob(src)` | `{ name, label, grade: number, isBoss: boolean, onDuty: boolean }\|nil` | |
| `Bridge.SetDuty(src, onDuty)` | `boolean` | Must make the client fire `rplab-taxi:client:jobUpdated` with the new duty |
| `Bridge.GetMoney(src, account)` | `number` | `account`: `'cash'\|'bank'` |
| `Bridge.AddMoney(src, account, amount, reason)` | `boolean` | |
| `Bridge.RemoveMoney(src, account, amount, reason)` | `boolean` | `false` when the balance is short. Don't let `bank` go negative. |
| `Bridge.IsAdmin(src)` | `boolean` | Should include `IsPlayerAceAllowed(src, Config.AdminAce)` |
| `Bridge.IsOwnedVehicle(plate, identifier?)` | `boolean` | The plate is in any player's garage, or in that character's if `identifier` is given. The plate may come padded with spaces, so trim it. |
| `Bridge._catalogByHash(hash)` | `{ model, label, price: number, category }\|nil` | Vehicle catalog lookup by model hash |
| `Bridge._catalogByCategory(category)` | `{ { model, label, price }, ... }` | |
| `Bridge.RegisterUsableItem(item, fn)` | nothing | `fn(src)` runs when the item is used. Called only when `Config.Tablet.item` is set. Not listed in the `shared.lua` comment, but the stock bridges provide it. |
| `Bridge._getItemCount(src, item)` | `number` | Used only without ox_inventory |
| `Bridge._removeItem(src, item, count)` | `boolean` | Used only without ox_inventory |
| `Bridge._addItem(src, item, count)` | `boolean` | Used only without ox_inventory |
| `Bridge._itemExists(item)` | `boolean` | Used only without ox_inventory |
| `Bridge._itemLabel(item)` | `string` | Used only without ox_inventory |

Lifecycle, which your file must wire to the framework's own events:

```lua
AddEventHandler('myfw:playerLoaded', function(src)
    TriggerEvent('rplab-taxi:server:playerLoaded', src)
end)

AddEventHandler('myfw:playerLogout', function(src)
    Bridge._unloaded(src) -- fires rplab-taxi:server:playerUnloaded(src, identifier)
end)
-- playerDropped is already handled in bridge/server/common.lua
```

`bridge/server/common.lua` provides the rest from these: `Bridge.Notify(src, ...)`, `Bridge.GetVehicleInfo`,
`Bridge.GetVehiclesByCategory`, `Bridge.RememberModel` and `Bridge.GiveKeysServer`.
`bridge/server/inventory.lua` provides `Bridge.GetItemCount/RemoveItem/AddItem/ItemExists/GetItemLabel`, which
use ox_inventory or fall back to the `_` functions above.

### Client bridge

| Function | Returns | Notes |
|---|---|---|
| `Bridge.IsLoggedIn()` | `boolean` | Required by the contract (currently not called by game code) |
| `Bridge.GetJob()` | same shape as the server `GetJob`, or `nil` | |
| `Bridge._notify(message, kind, duration, caption)` | nothing | Optional. ox_lib is used without it, or when `Config.Notify = 'ox'`. |
| `Bridge._showText(text)` / `Bridge._hideText()` | nothing | Optional. ox_lib text UI is used without them, or when `Config.TextUI = 'ox'`. |
| `Bridge._vehicleLabel(hash)` | `string\|nil` | Optional. The game label is used without it. |

Events your client file must fire:

| Event | Arguments | When |
|---|---|---|
| `rplab-taxi:client:playerLoaded` | none | Character loaded |
| `rplab-taxi:client:playerUnloaded` | none | Character logged out. Closes the tablet and drops the order. |
| `rplab-taxi:client:jobUpdated` | `job` (the `GetJob` shape) | Job change **and** duty change |
| `rplab-taxi:client:died` | none | Death or last stand. `baseevents:onPlayerDied/Killed` are caught anyway. |

```lua
if Bridge.framework ~= 'myfw' then return end

local function toJob(job)
    if not job then return nil end
    return { name = job.name, label = job.label, grade = job.grade or 0,
        isBoss = job.boss == true, onDuty = job.duty == true }
end

function Bridge.IsLoggedIn() return LocalPlayer.state.isLoggedIn == true end
function Bridge.GetJob() return toJob(exports.myfw:GetPlayerData().job) end

RegisterNetEvent('myfw:client:loaded', function() TriggerEvent('rplab-taxi:client:playerLoaded') end)
RegisterNetEvent('myfw:client:unloaded', function() TriggerEvent('rplab-taxi:client:playerUnloaded') end)
RegisterNetEvent('myfw:client:jobChanged', function(job) TriggerEvent('rplab-taxi:client:jobUpdated', toJob(job)) end)
```

`bridge/client/common.lua` provides `Bridge.Notify`, `Bridge.ShowText/HideText`, `Bridge.GetVehicleLabel`,
`Bridge.SetFuel` and `Bridge.GiveKeys`. `bridge/client/interaction.lua` provides
`Bridge.AddInteraction/RemoveInteraction` (ox_target, qb-target, or "walk up and press E").

### Phone adapters (`bridge/client/phone.lua`)

An adapter in the `ADAPTERS` table registers the tablet page as an app in a phone that adds apps at runtime:

```lua
ADAPTERS.myphone = {
    resource = 'my-phone',              -- default resource name
    register = function(res)            -- return false (or false, err) if the phone refused
        return exports[res]:AddApp({ id = APP_ID, name = Config.AppName, url = pageUrl(), icon = iconUrl() })
    end,
    unregister = function(res) exports[res]:RemoveApp(APP_ID) end,
    close = function(res) exports[res]:Close() end, -- optional: nil if the phone can't be closed by export
}
```

- Add the adapter name to `ORDER = { 'lb', 'qs' }` so that `Config.Phone.adapter = 'auto'` tries it. A
  specific value (`'myphone'`) forces it. `false` turns the app off.
- `Config.Phone.resource` overrides the resource name only for the adapter named in `Config.Phone.adapter`.
- `APP_ID` is the resource name. `pageUrl()` is the same URL as `PhoneAppUrl`. `iconUrl()` is
  `https://cfx-nui-rplab-taxi/html/img/app.svg`.
- Registration runs 1 s after start, again on `rplab-taxi:client:configSynced`, and 1 s after the phone
  resource (re)starts. The app is unregistered when `rplab-taxi` stops.
- `Bridge.PhoneAdapter()` returns the active adapter name or `nil`. `Bridge.ClosePhone()` calls `close` if
  it exists.

Phones without a runtime app API need nothing in this file. Load `exports['rplab-taxi']:PhoneAppUrl()` in an
iframe. The page talks to the resource through its own NUI callbacks. To close the whole phone (after
going on the line, for example), it sends `{ action = 'close' }` to `window.parent` with `postMessage`.
Your phone should handle that message.

### Custom vehicle keys (`Config.Keys = 'custom'`)

Keys are given only for rented depot cabs:

1. The server spawns the cab and calls `Bridge.GiveKeysServer(src, vehicle)`. It gives keys only for
   `qbx_vehiclekeys` and returns `false` for everything else, including `'custom'`.
2. The client warps the driver in, waits until the plate set by the server has replicated, and calls
   `Bridge.GiveKeys(vehicle, plate)` (`bridge/client/common.lua`). With `Config.Keys = 'custom'`, that calls
   `Config.GiveKeys(vehicle, plate)`.

```lua
-- config.lua (shared: the function runs on the client)
Config.Keys = 'custom'
Config.GiveKeys = function(vehicle, plate)
    exports['my-keys']:GiveKey(plate)
end
```

Set both in `config.lua`. `Keys` and `GiveKeys` are integration settings: the `rplab_taxi_overrides` file
can't change them, and functions aren't sent to clients. For a key system that works only on the server,
edit `Bridge.GiveKeysServer` in `bridge/server/common.lua` and return `true` from it. The client then
skips `Config.GiveKeys`.

## Database tables

`sql/install.sql` creates the tables on every start (`CREATE TABLE IF NOT EXISTS`). Columns added in later
versions are added by `Db.ensureColumn` / `Db.ensureIndex` in `server/main.lua`. `sql/locations.sql`
seeds the pickup points once, into an empty `rplab_taxi_locations`. `identifier` is always the character id.

| Table | Purpose |
|---|---|
| `rplab_taxi_drivers` | One row per driver: active and preferred tariff, unlocked tariffs, free and bonus cancels, playtime, rating totals and streaks |
| `rplab_taxi_ratings` | Every rating a driver received, linked to the trip |
| `rplab_taxi_trips` | Every trip (NPC and player rides): fare, tip, bonuses, depot fee, group leg, payment, end reason, passenger |
| `rplab_taxi_complaints` | Complaints about player rides: `unpaid` (from the driver), `killed` (from the passenger) |
| `rplab_taxi_tariff_history` | Tariff purchases, switches and resets, with fee and rating |
| `rplab_taxi_tariff_vehicles` | Vehicle models admins added to a tariff |
| `rplab_taxi_locations` | Pickup and drop-off points |
| `rplab_taxi_point_reports` | Driver proposals of new points and complaints about existing ones, with admin review status |
| `rplab_taxi_depots` | Depots: operator position and rental terms |
| `rplab_taxi_depot_spots` | Cab spawn spots of each depot |
| `rplab_taxi_rentals` | Cab rentals: state, terms, deposit, paid periods, close reason |
| `rplab_taxi_events` | Tasks and challenges from the admin constructor (goals, score, rewards as JSON; results) |
| `rplab_taxi_event_progress` | Per-driver task progress and completed cycles |
| `rplab_taxi_rewards` | Rewards inbox: options, chosen option, claim status |
| `rplab_taxi_boosts` | Active reward boosts (`tips`, `fare`, `crashes`) with trips left |
| `rplab_taxi_settings` | Balance values changed on the admin page; they override `config.lua` defaults |

Old rows are cleaned up by `Config.Retention` (see [configuration.md](configuration.md)). Other pages:
[README.md](README.md), [localization.md](localization.md), [player-guide.md](player-guide.md),
[troubleshooting.md](troubleshooting.md).
