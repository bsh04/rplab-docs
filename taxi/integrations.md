# Integrations

Everything that depends on the framework or on third-party resources goes through the open `bridge/` folder.
This page covers how integrations are picked, phones, the tablet item, calls from other resources and key
bindings.

## How an integration is picked

Each setting in `config.lua` takes `'auto'` or a fixed value. `'auto'` takes the **first running resource**
from the list below, in this order. Anything other than `'auto'` is used as is.

| Setting | `'auto'` checks, in order | Other values |
|---|---|---|
| `Config.Framework` | `qbx_core`, `qb-core`, `es_extended` | `'qb'`, `'qbx'`, `'esx'` |
| `Config.Target` | `ox_target`, `qb-target` | `'none'` (walk up and press E) |
| `Config.Fuel` | `ox_fuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, `qb-fuel`, `LegacyFuel` | `'none'` |
| `Config.Keys` | `qbx_vehiclekeys`, `qb-vehiclekeys`, `wasabi_carlock`, `qs-vehiclekeys`, `mk_vehiclekeys` | `'custom'`, `'none'` |
| `Config.Inventory` | `ox_inventory` | `'framework'` |
| `Config.Notify` | the framework's notifications if the bridge has them, else ox_lib | `'framework'`, `'ox'` |
| `Config.TextUI` | the framework's text UI if the bridge has it, else ox_lib | `'framework'`, `'ox'` |
| `Config.Phone.adapter` | `lb-phone`, `qs-smartphone-pro` | `'lb'`, `'qs'`, `false` (no app) |

To force one, set it in `config.lua`:

```lua
Config.Target = 'none'      -- no target even if ox_target runs
Config.Fuel = 'LegacyFuel'
Config.Notify = 'ox'
```

These settings are read once when the resource loads. Set them in `config.lua`, not in the overrides file
(see [Configuration](configuration.md)).

Notes:

- **Framework.** `qbx_core` is checked before `qb-core` because Qbox also answers to the name `qb-core`.
- **Target.** In `'auto'` mode the QBCore convar `setr UseTarget false` turns targeting off. Interactions from
  inside a vehicle are always "press E" points.
- **Fuel.** Used to fill a rented depot cab to 100. `ox_fuel` gets the `fuel` state bag; the others are called
  through the LegacyFuel-style `SetFuel` export.
- **Keys.** Given for a rented depot cab. `qbx_vehiclekeys` and current `qb-vehiclekeys` (with the `GiveKeys`
  server export) get them on the server; older `qb-vehiclekeys` and the rest on the client.
  `wasabi_carlock`, `qs-vehiclekeys` and `mk_vehiclekeys` follow the vendor's docs, not tested.
- **Inventory.** Without ox_inventory the framework's item functions are used (qb-inventory, ps-inventory,
  lj-inventory, ESX inventory). Qbox items always go through ox_inventory; on Qbox without it items can't be
  given or checked.
- **Notifications and text UI.** QBCore: `QBCore.Functions.Notify` and `DrawText`. ESX: `esx_notify` and
  `esx_textui` when they run. Qbox: ox_lib.

## Custom keys

For a key resource not in the list, give keys with your own function. It runs on the client with the cab and its
plate:

```lua
Config.Keys = 'custom'
Config.GiveKeys = function(vehicle, plate)
    exports.my_keys:GiveKey(plate)
end
```

`exports.my_keys:GiveKey` is an example: call whatever your key resource provides.

## Phones

The tablet page also runs as a phone app. The app name is the convar `rplab_taxi_app_name` (default `TAXI`):

```cfg
setr rplab_taxi_app_name "My Taxi"
```

| Phone | How the app gets there | Status |
|---|---|---|
| `lb-phone` | Registers itself through `AddCustomApp` | Follows the vendor's docs, not tested |
| `qs-smartphone-pro` | Registers itself through `addCustomApp` | Follows the vendor's docs, not tested |
| Other phones that open an iframe | Load the URL from `exports['rplab-taxi']:PhoneAppUrl()` | — |
| qb-phone and its forks | No runtime app API: the phone needs a patch that adds an app with an iframe loading `PhoneAppUrl()` | — |
| npwd | No adapter. If you build an npwd app that shows an iframe, load `PhoneAppUrl()` in it | Not supported |

```lua
Config.Phone = {
    adapter = 'auto',   -- 'auto' | 'lb' | 'qs' | false (no app)
    resource = nil,     -- renamed phone resource, used with adapter = 'lb' or 'qs'
}
```

- **Renamed phone resource.** Set both: `adapter = 'lb'` and `resource = 'my-phone'`. `resource` is ignored
  with `adapter = 'auto'`.
- **Restarting the phone** re-registers the app after a second.
- **qs-smartphone-pro** has no export to close the phone, so the app leaves closing to the phone's own button.
- If the phone rejects the app, the client console prints `phone app: <resource> did not take the app (...)`.
  `bridge/client/phone.lua` is open: adjust the fields there if your phone version wants others.

### Iframe phones

Client exports:

| Export | Returns |
|---|---|
| `exports['rplab-taxi']:PhoneAppUrl()` | `https://cfx-nui-rplab-taxi/html/index.html?embed=phone` |
| `exports['rplab-taxi']:AppName()` | The app name (`Config.AppName`) |

The page talks to `rplab-taxi` through its own NUI callbacks; the phone only has to show it. To close the whole
phone (after going on the line, for example), the page sends `{ action = 'close' }` to the parent frame with
`postMessage`. Handle that message in your phone if you want this.

Players without a phone integration can open "Call a taxi" with the `/taxicall` command
(`Config.Rides.command`; `false` removes it).

## Tablet item

Off by default: the tablet opens with `/taxi` and F6. To open it with an item:

1. Add the item to your inventory (below).
2. Set `Config.Tablet.item = 'taxi_tablet'`.
3. Optional: `Config.Tablet.itemRequired = true` makes drivers carry the item for `/taxi` and the tablet key
   too. "Call a taxi", the phone app and admins don't need it.
4. Put an image `taxi_tablet.png` into your inventory's image folder.

The resource registers the item as usable with the framework; using it opens the tablet (or the menus when
`Config.Tablet.enabled = false`).

**qb-core** — `qb-core/shared/items.lua`:

```lua
taxi_tablet = { name = 'taxi_tablet', label = 'Taxi tablet', weight = 500, type = 'item', image = 'taxi_tablet.png',
    unique = true, useable = true, shouldClose = true, description = 'Orders, earnings and rating' },
```

**ox_inventory** — `ox_inventory/data/items.lua`. If your setup doesn't pass the framework registration to
ox_inventory, the client export opens the tablet directly:

```lua
['taxi_tablet'] = {
    label = 'Taxi tablet', weight = 500, stack = false, close = true, consume = 0,
    client = { export = 'rplab-taxi.useTablet' },
},
```

**ESX without ox_inventory**:

```sql
INSERT INTO items (name, label, weight) VALUES ('taxi_tablet', 'Taxi tablet', 1);
```

## Radial menus and other resources

Other resources (radial menus, job menus, F-menus) can open the taxi UI and run actions through client events,
commands and an export.

### Client events

| Event | What it does | Trigger from |
|---|---|---|
| `rplab-taxi:client:openMenu` | Opens the tablet, or the ox_lib menus when `Config.Tablet.enabled = false` (same as `/taxi`) | Client or server (net event) |
| `rplab-taxi:client:openTablet` | Opens the tablet | Client |
| `rplab-taxi:client:toggleLine` | Goes on / off the line | Client |
| `rplab-taxi:client:startOrder` | Same as `toggleLine` | Client |
| `rplab-taxi:client:cancelOrder` | Cancels the current order | Client |
| `rplab-taxi:client:toggleMeter` | Shows / hides the meter | Client |
| `rplab-taxi:client:runMeter` | Starts / stops the meter | Client |
| `rplab-taxi:client:showRating` | Shows the driver's rating | Client |
| `rplab-taxi:client:openTariffs` | Opens the tariffs menu | Client |

Client-only events are triggered with `TriggerEvent` from client code of another resource. `openMenu` can also be
sent from a server with `TriggerClientEvent('rplab-taxi:client:openMenu', src)`.

The client export `exports['rplab-taxi']:useTablet()` does the same as `openMenu`.

Example entry for qb-radialmenu (`config.lua`, inside the taxi job items):

```lua
{
    id = 'taxi_tablet',
    title = 'Taxi tablet',
    icon = 'taxi',
    type = 'client',
    event = 'rplab-taxi:client:openMenu',
    shouldClose = true,
},
```

Example with ox_lib's radial menu:

```lua
lib.addRadialItem({
    id = 'taxi_line',
    label = 'Taxi line',
    icon = 'taxi',
    onSelect = function() TriggerEvent('rplab-taxi:client:toggleLine') end,
})
```

### Commands

| Command | What it does |
|---|---|
| `/taxi` | Opens the tablet, or the ox_lib menus when the tablet is disabled |
| `/taxitablet` | Toggles the tablet (bound to the tablet key) |
| `/taximenu` | Opens the ox_lib driver menu (line, cancel, meter, tariffs, rating, point markers) |
| `/taxiadmin` | Opens the ox_lib menu of tariff vehicle lists (admins) |
| `/taxicall` | Opens "Call a taxi" for anyone. Name from `Config.Rides.command`; `false` removes it |
| `/taxiorder` | Toggles the line. Exists only when `Config.OrderKey` is set |
| `/taxiaccept`, `/taxidecline` | Driver: accept / decline a player ride offer |
| `/taxidebug` | Admin debug info. Exists only with debug on, see [Troubleshooting](troubleshooting.md#debug-mode) |
| `taxitemplates` | Server console only: adds the example task drafts again |

### Key mappings

Keys are registered with `RegisterKeyMapping`, so players can rebind them in *Settings → Key Bindings → FiveM*.
The config value is only the default; GTA remembers a key once a player has it bound.

| Command | Default key | Config |
|---|---|---|
| `taxitablet` | F6 | `Config.Tablet.key` |
| `taxiaccept` | Y | `Config.Rides.acceptKey` |
| `taxidecline` | unbound | `Config.Rides.declineKey` (`false` = unbound; an offer not accepted in time is declined) |
| `taxiorder` | none, command not created | `Config.OrderKey` (for example `'J'`; `false` = the line is toggled from the tablet / app only) |

## Adapting to another framework

1. Open `bridge/shared.lua`. Its header lists every function a framework file has to provide, on the server
   (`Bridge.GetIdentifier`, `Bridge.GetJob`, `Bridge.SetDuty`, `Bridge.GetMoney`, `Bridge.AddMoney`,
   `Bridge.RemoveMoney`, `Bridge.IsAdmin`, `Bridge.IsOwnedVehicle`, the vehicle catalog and item functions) and on
   the client (`Bridge.IsLoggedIn`, `Bridge.GetJob`, optional notify / text UI / vehicle label), plus the events
   each side must fire.
2. Copy `bridge/server/qb.lua` and `bridge/client/qb.lua` as a template. Each file starts with
   `if Bridge.framework ~= 'qb' then return end`: change it to your framework's key.
3. Add the key to `SUPPORTED` and to the detection in `bridge/shared.lua`, or set `Config.Framework` to it.

You can also fix a single function for your server in the existing file, for example `Bridge.IsOwnedVehicle` for
a garage with its own table, `Bridge.GetCharacterNames` for offline names on the leaderboard, or
`Bridge.GetPhoneNumber` on ESX (it reads the player variable `phoneNumber`). Exports and server events for
integrations are listed in [Developer API](developer-api.md).
