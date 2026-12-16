# Admin guide

What admins can do in game: moderate pickup points, set which vehicles a tariff accepts, manage depots, settle
complaints about player rides, build tasks and challenges, and tune balance values without a restart. For
what drivers see, see [player-guide.md](player-guide.md). For config options, see
[configuration.md](configuration.md).

## Who is an admin

A player is a taxi admin if any of these is true (`Bridge.IsAdmin` in `bridge/server/*.lua`):

| Framework | Admin when |
|---|---|
| any | the ACE `rplab.taxi.admin` (`Config.AdminAce`) is allowed |
| any | the ACE `command` is allowed (the right to run any command) |
| QBCore | `QBCore.Functions.HasPermission` with `god` or `admin` |
| Qbox | the ACE `group.admin` is allowed |
| ESX | the player's group is `admin` or `superadmin` |

To give taxi admin rights alone, without other admin powers:

```cfg
add_ace group.moderator rplab.taxi.admin allow
```

Admins open the tablet without the taxi job and without the tablet item. Without the job they see **Call a
taxi**, **Leaderboard** and the admin tools.

## Admin tools in the tablet

Open the tablet (`/taxi`, F6 or the phone app) and press **Admin tools** at the bottom of the sidebar. The
sidebar switches to the admin pages; **Back to the app** returns to the driver pages. The **Admin tools**
button shows a badge with the number of pending point requests plus open complaints.

| Page | What it is for |
|---|---|
| **Points** | Driver requests about pickup points; adding and removing points |
| **Tariff vehicles** | Which models each tariff accepts |
| **Depots** | Depots, their operator, spawn spots and rental terms |
| **Complaints** | Complaints about player rides |
| **Constructor** | Tasks and challenges with rewards |
| **Balance** | Time of day, line streak and group settings without a restart |

**Constructor** is hidden when `Config.Events.enabled = false`. All admin actions are checked on the server.

<!-- screenshot: admin sidebar with badges on Points and Complaints -->

## Points

Pickup points are where NPC clients wait and get out. About 1000 points are seeded on the first start; they
live in the `rplab_taxi_locations` table.

### Requests tab

Pending driver requests, oldest first. Each card shows the type (**New point** or **Report**), the date,
**From** (the driver's name), the distance from you, the reason and the comment. If the reported point was
already removed, the card says "The point is already removed".

| Button | What it does |
|---|---|
| **Route** | Sets a GPS waypoint to the point |
| **Accept** | **New point**: adds it (refused with "Too close to another taxi point" if a point appeared within `60` m since). **Report**: removes the point and closes every other pending report about it |
| **Reject** | Closes the request without changes |

The driver gets a notification either way if online. Of two admins pressing at once, only one gets through.

<!-- screenshot: Points → Requests with one new point and one report -->

### Manage tab

Changes apply immediately, without review.

- **Show points around me**: yellow markers within 100 m.
- **Add a point**: a point where you stand, facing your direction. Refused within `60` m of another point
  (`Config.Points.minSpacing`).
- **Remove a point**: removes the point you stand on (within `15` m, `Config.Points.standRadius`).

The same add / remove buttons are in `/taximenu` → **Pickup points** for admins.

## Tariff vehicles

Lists of models for each tariff except the base one (Economy accepts any car). The page has a tab per tariff
and a note with its rule:

- "Only vehicles from the list below qualify." (`listOnly`, Business by default);
- "Vehicles from $X qualify by themselves. The list below adds cheaper ones." (`priceFloor`, Comfort $30,000,
  Comfort+ $50,000 by default);
- "Any vehicle qualifies, the list below is extra."

**Add a vehicle**: type a spawn name (for example `schafter3`) and press **Add**, or sit in the car and press
**Add the vehicle I am in**. **Added manually** lists your models with **Remove**. **From catalog categories**
lists models that join by `categories` in `Config.Tariffs` (Business: `executive`, if your catalog has it) at
or above the price floor; remove those in the config only.

Changes apply to the next order. Rented depot cabs always stay on Economy.

`/taxiadmin` opens the same lists as ox_lib menus (add the vehicle you sit in, remove a model).

<!-- screenshot: Tariff vehicles → Business with manual and catalog lists -->

## Depots

A tab per depot, plus **+ New**. Depots, spots and terms live in the database. One depot is created from
`Config.Depots.seed` when the table is empty.

### Creating a depot

Stand where the operator should stand, facing the way they should face, on foot. On **+ New** enter a
**Name** and press **Create here**. A new depot gets the terms from `Config.Depots.defaults`: `10%`
commission, `$500` per `60` min, deposit `$2000`.

### Rental terms

| Field | Range | Meaning |
|---|---|---|
| **Name** | up to 64 characters | Blip and menu title |
| **Commission per trip, %** | 0–100 | Share of every fare made in this depot's cab. Not taken from tips |
| **Rent per period** | 0 or more | Charged at pickup and at the start of every next period |
| **Period, min** | 1–1440 | Only the driver's online time counts. Every started period is paid right away |
| **Deposit** **On** / **Off**, **Deposit amount** | 0 or more | Taken at pickup, returned on return, kept if the cab is given up or seized |

Press **Save**. New terms apply to new rentals; open rentals keep the terms they started with.

### Operator and spawn spots

- **Operator**: the distance from you, **Route**, **Move here** (on foot; the operator takes your position and
  heading).
- **Spawn spots**: a cab goes to the first free spot. **Add a spot here**: stand on the spot or park a vehicle
  there; its position and heading are used. Each spot has **Route** and **Remove**. Ownerless traffic standing
  on a spot is removed when a cab is handed out; player cars, other cabs and script vehicles are not. With no
  spots the depot can't rent cabs.
- **Open rentals: N**.
- **Delete depot** removes the depot and its spots. It is refused while the depot has open rentals.

Depot changes are sent to all players at once (blip, operator ped).

<!-- screenshot: Depots page with terms, operator row and three spawn spots -->

## Complaints

Complaints about player rides, the last 50, open ones first. Each card shows the type, date, trip number,
driver, passenger, tariff, car and plate, distance, payment, price, paid amount, how the ride ended and the
passenger's comment.

### "Didn't pay in full"

Filed by the driver from the trip receipt when the passenger paid less than the price.

| Button | What it does |
|---|---|
| **Close** | Closes without money |
| **Pay the driver $X** | Pays the rest of the price to the driver's bank, created from nothing |
| **Take $X from the passenger** | Takes the rest from the passenger (the ride's payment account first, then the other one; all or nothing) and pays it to the driver |

Both money actions need the driver online; taking money needs the passenger online too. If the money can't be
moved, the complaint stays open.

### "Died through the driver's fault"

Filed by the passenger from the ride result screen when they died during the ride. Tick one or both and press
**Send**, or press **Close**:

- **0 to the driver's rating**: adds a 0 rating; works for an offline driver too. It can make the driver lose
  a tariff.
- **Compensate the passenger $X**: pays `Config.Rides.killedCompensation` (`$1000`) to the passenger's bank,
  created from nothing. Needs the passenger online. Set the value to `0` to hide this option.

<!-- screenshot: Complaints page with an unpaid complaint -->

## Constructor

Tasks and challenges for drivers, built in game without config edits or a restart.

### The list

**New task**, **New challenge** and a filter button (**Status**, **Type**). Each card shows the goals or the
score, the reward, how many drivers finished it (**Done by**) and the status: **Draft**, **Scheduled**,
**Running**, **Finished**, **Cancelled**.

| Button | Shown for | What it does |
|---|---|---|
| **Edit** | drafts | Edit everything |
| **Edit texts** | published | Change title and description; a challenge can also be extended |
| **Publish** | drafts | Start it |
| **Delete** | drafts | Delete the draft |
| **Cancel task** / **Cancel challenge** | published | Stop it. A task keeps the rewards already given; a cancelled challenge ends without results and gives no prizes |

### Templates

On the first start with no events, 7 example drafts are created (`Config.Events.templates`): "First shift",
"Night driver", "Faster than the wind", "The more the merrier", "Service star" (tasks), "Race of the week" and
"Careful driver" (challenges). They are drafts: nothing runs until you publish. To add them again, run
`taxitemplates` in the **server console**.

### Tasks

A task is personal and has no end. Every driver counts from the moment it is published (older trips don't
count). All goals reached → the reward goes to the driver's inbox. A **Repeatable** task starts over after
each reward. At most `20` tasks run at once (`Config.Events.maxActiveTasks`).

Form: **Title** (64 characters), **Description (optional)** (500 characters; the goals are described
automatically), **Repeatable**, **Goals (all of them)** (1–5, **+ Goal**), **Reward**.

Progress is re-checked after every trip and every rating of a player ride.

### Goals

| Field | Meaning |
|---|---|
| **What counts** | The metric (table below) |
| **Target** / **Target, miles** | The value to reach |
| **Rating X** | For the two rating-run metrics |
| **Min rated trips** | For **Average rating**: fewer rated trips count as 0 |
| **Within days (empty - no limit)** | Rolling window of the last N days (up to 365) |
| **Tariffs (none - any)** | Only trips on these tariffs |
| **Passengers (pick one)** | **NPC** or **players** |
| **Extra conditions (both allowed)** | **groups only**, **hurried only** (NPC only) |
| **Time of day (in game)** | One of the `Config.TimeOfDay` periods. NPC trips only, and not with every metric |
| **Min trip fare** | Only trips with a total of at least this |

| Metric | Counts |
|---|---|
| **Trips** | Completed trips |
| **Earned** | Money got, tips included; boost money excluded |
| **Distance** | Miles, including partly paid player rides |
| **Tips** | Tips received |
| **Best trip** | The most expensive single trip |
| **Hurried clients in time** | Hurried NPC passengers delivered on time |
| **Average rating** | Average trip rating; needs **Min rated trips** |
| **Failed trips** | Failed and paid-cancelled trips. Not robberies, not player rides the passenger ended. Challenges only |
| **Trips in a row with a rating of X+** | Longest run of rated trips at X or more |
| **Rating kept at X+ for N trips** | Longest run of trips during which the driver's rating (average of the last 50) stayed at X or more. No filters |

The form refuses combinations that would always count 0: player rides with groups, hurry or time of day.

### Rewards

One reward per task with 1–6 options; with several options the driver picks one when claiming (**+ Option
(or)**).

| **Reward type** | Fields |
|---|---|
| **Money** | **Card** (bank) or **Cash**, **Amount** |
| **Item** | **Item name**, **Count** (1–1000). The item must exist in the inventory. On Qbox without ox_inventory items can't be given |
| **Tariff unlock** | A tariff, or "of choice". The driver gets it as if bought. "Of choice" offers only tariffs the driver doesn't own and whose rating they have; a fixed tariff waits until the driver's rating reaches it |
| **Free cancels** | **Count** (1–100), spent after the tariff's own free cancels run out |
| **Boost** | **Boost effect**: **Tips** (+1–100% of the fare to the tip, when the passenger tips at all), **Bonus** (+$1–100,000 per trip), **Collisions** (+1–5 allowed collisions per order; each extra one costs the tariff's last step of the ladder, at least 1); **Lasts for trips** (1–1000). Each completed NPC trip (each group passenger) uses one trip |

Rewards land in the driver's inbox (tablet → **Events & rewards** → **Rewards**) and are claimed there, also by
players who were offline when they earned them.

### Publishing

**Save draft** keeps it as a draft. **Publish** or **Save and publish** starts it: drivers start counting from
now and get a notification. After publishing, goals and rewards can't change, only the title and the
description.

<!-- screenshot: task editor with two goals and a reward with two options -->

### Challenges

A contest over a period. Who has the most (or the fewest) of a metric wins.

| Section | Fields |
|---|---|
| Header | **Title**, **Description**, **Start**, **End** (your computer's time; players see it in their own time zone). At most 90 days |
| **What is compared** | **Metric**, **Most wins** / **Fewest wins**, **Min trips to be counted** (required for **Fewest wins**, otherwise one trip would win), filters as for goals |
| **Extra conditions (optional)** | Up to 3 goals, each over the whole period. Only drivers who reached all of them are counted |
| **Rewards** | 1–10 slots (**+ Reward**). **Who gets it**: **Places** (**From place**–**To place**, 1–1000), **Every participant**, **By a goal** (everyone who reached a goal). Each slot has reward options as in tasks |

Publishing makes the challenge **Scheduled** (or **Running** if the start has passed); drivers are notified
when it is published, when it starts and when it ends. Ties are broken by the number of trips. The board is a
snapshot rebuilt every `5` min (`Config.Events.refreshMinutes`); starts and ends are caught within 30 s, also
after a restart. At the end the final board is counted up to the end time, rewards go to the inboxes and
each participant is told their place. A published challenge can be extended (a later **End**), never shortened.

## Balance

Balance knobs changed without a restart. The values from `config.lua` (with your overrides file) are the
defaults; changed values are stored in the `rplab_taxi_settings` table and applied on the next start too.

| Section | Fields |
|---|---|
| **Time of day** | **On**; per period (night, morning rush, evening rush): **From hour**, **To hour**, **Multiplier** |
| **Streak on the line** | **On**; per step: **From trip**, **Bonus, %** |
| **Groups** | **On**; **Next drop-off, meters**: **From**, **To**, **Not closer** |
| **Group chances by tariff** | Per tariff (not Business): **Two, %**, **Three, %** |

A changed value is marked **changed** with a button that puts the config value back; an empty field is saved as
the config value too. Press **Save**. Saving
checks that a period doesn't start and end at the same hour, that "not closer" ≤ "from" ≤ "to", and that two
and three passengers together are at most 100% per tariff. A value equal to the config one is removed from the
database. If you later change the config so that the stored set breaks these rules, the stored values are
ignored and the console says so.

Periods, steps and tariffs themselves (their ids and number) stay in the config.

<!-- screenshot: Balance page with a changed night multiplier -->

## Commands

| Command | Who | What it does |
|---|---|---|
| `/taxiadmin` | admins | ox_lib menus with the tariff vehicle lists |
| `/taximenu` | drivers, admins | ox_lib menus; admins also get **Add a point** / **Remove a point** under **Pickup points** |
| `/taxi`, `/taxitablet` | drivers, admins | The tablet |
| `taxitemplates` | server console only | Adds the 7 example drafts to the constructor again |
| `/taxidebug` | admins, only with `Config.Debug` (or `setr rplab:debug 1`) | Shows framework, job, duty and money, and places a test interaction point |

Driver commands are listed in [player-guide.md](player-guide.md#commands-and-keys). Events for radial menus
and other resources are in [developer-api.md](developer-api.md).

## What is stored in the database

Tables are created on the first start (`sql/install.sql`).

| Table | What it keeps |
|---|---|
| `rplab_taxi_drivers` | Per driver: active, chosen and bought tariffs, bonus cancels, on-duty playtime, free cancel marks, rating totals |
| `rplab_taxi_ratings` | Every rating (the rating is the average of the last 50). Never cleaned |
| `rplab_taxi_trips` | Every trip, NPC and player: status, tariff, distance, fare parts, tip, total, rating, receipt breakdown, depot commission, bonuses, group, player ride details |
| `rplab_taxi_tariff_history` | Tariff changes: bought, reward, lost by rating |
| `rplab_taxi_tariff_vehicles` | Models admins added to tariff lists |
| `rplab_taxi_locations` | Pickup points |
| `rplab_taxi_point_reports` | Driver proposals and reports, with the review |
| `rplab_taxi_depots`, `rplab_taxi_depot_spots` | Depots with their terms, operator position and spawn spots |
| `rplab_taxi_rentals` | Cab rentals: terms, paid periods, deposit, state, close reason |
| `rplab_taxi_complaints` | Complaints about player rides and how they were settled |
| `rplab_taxi_events` | Tasks and challenges (drafts too), with the final board of finished challenges |
| `rplab_taxi_event_progress` | Task progress per driver |
| `rplab_taxi_rewards` | Reward inboxes: pending, claimed, declined |
| `rplab_taxi_boosts` | Active boosts with trips left |
| `rplab_taxi_settings` | Values changed on the **Balance** page |

Old records are cleaned on start and once a day (`Config.Retention`): closed rentals, claimed and declined
rewards, reviewed point requests, tariff history, progress of cancelled tasks after `180` days. Trips are kept
forever by default (`tripsDays = 0`), because the leaderboard, "All time" and task progress are counted from
them.

Player UI settings (tablet size, meter position) are stored on each player's PC (KVP), not in the database.
