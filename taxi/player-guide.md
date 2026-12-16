# Player guide

This page describes what a taxi driver (and a passenger who calls a cab) sees in game. You can share it with
your players. Every number below is the default from `config.lua`; your server may have changed it (see
[configuration.md](configuration.md)). Money is shown with the default currency `$`.

## Getting started

1. **Get the taxi job.** The job is `taxi` by default (`Config.Job.name`). How you get it depends on the server:
   a job center, an employer, an admin.
2. **Get a car.** Rent a cab at a taxi depot, or drive your own car. By default any car you drive works,
   even one that isn't yours (`Config.AllowPersonalVehicles`, `Config.AllowUnownedVehicles`).
3. **Open the tablet** and press **Go on the line**. Clients start coming.

The shift (on duty) starts when you rent a cab or go on the line. It ends when you return or give up the cab.
Leaving the line doesn't end the shift.

## The taxi depot

A depot is an operator NPC with a taxi blip on the map (the default depot is "Downtown Cab Co."). Walk up to
the operator on foot and use the target, or press **E** without a target script. Only players with the taxi
job can talk to the operator.

<!-- screenshot: the depot operator menu with "Rental terms" and "Rent a cab" -->

### Renting a cab

The menu shows **Rental terms**: rent per period, the deposit and the commission. Default terms of a new
depot: `$500` per `60` min, deposit `$2000`, `10%` commission per trip. Admins set the terms for each depot.

Press **Rent a cab**. The first rent period and the deposit (`$2500` with the default terms) are taken from your
**bank** account (`Config.Depots.account`). The cab appears at the first free spawn spot, you are put behind
the wheel with the keys and a full tank. The plate is `TAXI` plus the rental number.

- You can have one rented cab at a time. Return it (or give it up) at the depot you took it from.
- A rented cab always works on the **Economy** tariff and gets no per-mile bonus for the car price.
- The depot takes its commission from every trip fare made in its cab, NPC or player ride. Tips are not
  touched.
- The terms are fixed when you rent. Later changes by an admin don't affect your rental.

### Rent

Rent is prepaid: one period at pickup, then one more at the start of every next period of **your online
time** while the cab is out. Offline time doesn't count.

| Situation | What happens |
|---|---|
| Money in the account | The period is charged: "Cab rent: $500 charged" |
| No money, deposit is enough | The period is taken from the deposit |
| No money, deposit too small | A warning, then after `5` min (`graceMinutes`) the depot takes the cab and keeps the deposit. The shift ends |

### Logging out and coming back

When you leave the server, the cab is removed and waits in the lot. No rent is charged while it waits. When
you come back you get a reminder; talk to the operator and press **Take the cab**. The same happens after a
server restart.

### Returning the cab

Drive the cab within `40` m of the operator (`returnRadius`), get out and press **Return the cab**. The deposit
comes back in full whatever shape the cab is in. The rental closes and your shift ends.

### Losing the cab

If the cab is destroyed or disappears, you get "Your rented cab is gone". **The rent keeps running** until you
tell the operator: press **I won't return the cab**. The rental closes, the deposit is kept, the shift ends.
You can also give up a cab that is waiting in the lot the same way.

If you return or give up the cab during an order, the order is dropped without a penalty.

## Opening the tablet

| Way | Notes |
|---|---|
| `/taxi` | Opens the tablet. If the server turned the tablet off (`Config.Tablet.enabled = false`), opens simple menus instead |
| Key **F6** | "Taxi: tablet" in GTA settings → Key Bindings → FiveM; you can rebind it |
| Tablet item | Only if the server set `Config.Tablet.item`. If `itemRequired` is on, you need the item for `/taxi`, `/taximenu` and the key too |
| Phone app | lb-phone, qs-smartphone-pro or another phone if the server added it. The app is named `TAXI` unless the server renamed it |
| `/taximenu` | Simple ox_lib menus: line, cancel, meter, tariffs, rating, pickup points |

The tablet is for taxi drivers. Other players can open only **Call a taxi** and the **Leaderboard** (through
the phone app or `/taxicall`).

The tablet header shows your status (**Off duty**, **On duty**, **On the line**) and quick buttons:
**Go on the line** / **Leave the line**, **Cancel the order** (while you can still cancel), **Drop the ride**
(an accepted player ride before the passenger got in).

<!-- screenshot: tablet header with the status badge and the quick action buttons -->

## The line and NPC orders

### Going on the line

Sit behind the wheel and press **Go on the line** (or a key if the server set `Config.OrderKey`). While you are
on the line, a new search starts a few seconds after every finished order.

You leave the line when:

- you press **Leave the line** (during an order: "You'll leave the line after this order");
- you get out of the car between orders;
- a trip fails, a client waits too long, or you are robbed;
- your car doesn't fit (for example, too damaged for the tariff). The message says why.

If there are no clients within `1000` m, the search just repeats every `15` s.

### Waiting for a client

The wait depends on your rating. At 5.0 it is 2.5–5 s; every 0.1 below 5.0 adds up to 2 s more
(`Config.Search`). Example: at a rating of 4.0 you wait 12.5–25 s.

Before every order the tariff is picked by your car (see [Tariffs](#tariffs)). If it changes you get
"Tariff for this car: …".

### Pickup

The client appears at a pickup point near you (one of the 6 nearest within `1000` m, preferably not closer than
`150` m) and is marked on your GPS. Drive up, and within `20` m press **[E] Call the passenger**. The
passenger walks to the car and gets in. If they can't get in within `20` s ("The passenger couldn't get in.
Park closer"), park closer and call again.

A client nobody picks up within `10` min leaves: the order closes without a penalty and you leave the line.

### The ride

The meter appears and the drop-off is on your GPS. The meter counts your progress along the GPS route, so
detours are not paid. Paid distance is also capped at twice the straight distance between the points.

- Price per mile: `$100` plus a bonus by the car's catalog price: up to `+$200` for a car worth up to `$100,000`,
  up to `+$400` for a car worth `$1,000,000` (`Config.Meter`). Rented cabs get no bonus.
- The tariff multiplies the fare and caps it (see the table in [Tariffs](#tariffs)).

The trip fails, with no payment and a 0 rating, when:

| Reason | Message |
|---|---|
| The passenger is thrown out of the car | "The passenger was thrown out of the car…" |
| The car is badly damaged (health below `300`) | "The car is badly damaged. Trip failed, get it repaired" |
| More collisions than the tariff allows | "The passenger ended the trip because of crashes. No payment" |
| You die during the trip | "Trip interrupted, the order is closed" |

### Drop-off

Within `20` m of the drop-off marker press **[E] Drop off the passenger**. You get a notification with the total,
the trip rating and your new average. The full breakdown is in the tablet, page **Trips**.

<!-- screenshot: the meter during a ride with a hurried passenger (timer visible) -->

## Passenger traits

| Trait | Chance | What it means for you |
|---|---|---|
| In a hurry | `15%` | A timer appears on the meter, counted from the road distance at a pace of 30–60 mph. On time: the fare gets `+N%`, where N is the pace in mph (40 mph → +40%). Late: `−N%` from the fare and `−3.0` to the trip rating. "Calibrating" on the timer means the road distance is still being measured |
| Cautious | `15%` (never in a hurry at the same time) | Asks you to stay under 40–60 mph. Above it the passenger complains; every `5` s above the limit counts as speeding: `−0.5` to the trip rating (at most 2 times) and no tip for the trip. The trip never fails for speeding |
| Picky | `10%` | Takes off a random 0.01–1.00 from the trip rating. Nothing you can do about it |
| Group | 2 people `15%`, 3 people `5%` (not on Business) | See below |

### Groups

A group of 2–3 passengers waits at one point. The group size never exceeds the free passenger seats your car
had when the order was given. If you arrive with fewer free seats, the order fails with a 0 from every
passenger.

The passengers are driven one after another. Each one is a separate leg: the meter starts from zero at the
previous drop-off, the next drop-off is `500`–`1000` m away, and each leg has its own rating, collision limit,
hurry timer or speed limit, and its own trip record. A passenger thrown out gives a 0 alone; a wrecked car or a
dead driver gives a 0 from everyone still aboard. Groups are never robbed and you get no player ride offers
while driving one.

## Payment

The fare is paid to your **cash** (`Config.PayoutAccount`). It is counted like this:

1. Meter fare: paid miles × price per mile.
2. × tariff multiplier.
3. Hurried passenger: + or − the hurry percent.
4. Capped by the tariff payout cap.
5. \+ time of day bonus and line streak bonus (both counted from the capped fare, on top of the cap).
6. \+ tip (see below).
7. − depot commission (rented cabs only; from the fare, not from the tip).
8. \+ boosts from rewards, if you have any.

Some servers also give items after a trip (`Config.TripRewards`, off by default).

### Tips

A passenger tips only if the trip rating is at least `3.0` and there was no speeding. The tip grows with the
rating up to about `12%` of the fare at 5.0, with a random spread of ±2% (`Config.Rating.tip`).

### Time of day

NPC trips pay more at certain in-game hours (`Config.TimeOfDay`):

| Period | Hours | Bonus |
|---|---|---|
| night | 22:00–05:00 | +30% |
| morning rush | 07:00–10:00 | +15% |
| evening rush | 17:00–20:00 | +15% |

### Line streak

NPC trips in a row on the line give a bonus (`Config.LineStreak`): from the 3rd trip `+5%`, from the 5th `+10%`,
from the 10th `+20%`. Every passenger of a group counts as a trip. The streak starts over when you leave the
line, a trip fails or you pay for a cancel with a 0. It survives a robbery and a server-side error.

## Cancelling an order

Use **Cancel the order** in the tablet. You can't cancel once the passenger is aboard or boarding.

| When | Cost | Line |
|---|---|---|
| While still looking for a client | Free | You leave the line |
| The client is already waiting | One free cancel; with none left, the trip is rated 0 | You stay on the line |

Free cancels are counted per hour of on-duty playtime (`Config.FreeCancelWindowMinutes = 60`). The number
depends on the tariff of the order: Economy `5`, Comfort `3`, Comfort+ `2`, Business `1`. When they run out,
bonus cancels from rewards (if you have any) are spent before a cancel costs a 0. The message tells you how many are left and when the next one
comes back.

Dying on the way to a waiting client costs the same as a cancel.

## Rating

Your rating is the average of your last `50` trip ratings (`Config.Rating.window`). With no ratings it is 5.0.
Every trip starts at 5.0 and loses points:

| Cause | Loss |
|---|---|
| Collisions | By the tariff's ladder (below). The ladder holds the total for the number of collisions: on Economy 1 collision = −1, 2 collisions = −3 in total (the notification says −1, then −2), the 3rd ends the trip |
| Body damage | (1000 − body health) / 250, at most −1.00. The first passenger counts it from an intact body, so **an already damaged car loses rating on every trip**. Later passengers of a group count only new damage |
| Speeding with a cautious passenger | −0.5 per speeding, at most 2 times |
| Late with a hurried passenger | −3.0 |
| Picky passenger | −0.01 to −1.00 |

Collision ladders (`crashPenalties`): Economy and Comfort `1, 3` (third collision fails), Comfort+ `3` (second
fails), Business none (the first collision fails).

A trip rated **0**: a paid cancel, a failed trip (thrown out, too many collisions, wrecked car, not enough
seats for a group, death), or an admin decision on a complaint.

**No rating at all**: a cancelled search, a client who left after 10 minutes, a robbery, a logout or crash, a
server error, a trip done faster than any car could ("The trip wasn't counted").

Player rides add the passenger's rating (1–5 stars) to the same window.

Your rating is on the **Summary** page and in `/taximenu` → **My rating**.

## Tariffs

Tariffs are on **Settings** → **Tariff**. One tariff is active at a time.

| Tariff | Rating | Car condition | Car | Fee | Pay | Payout cap | Free cancels |
|---|---|---|---|---|---|---|---|
| Economy | any | from 75% | any, including rented cabs | free | x1.0 | $5,000 | 5 |
| Comfort | 3.5+ | from 80% | worth $30,000+ or from the list | $3,000 | x1.5 | $7,500 | 3 |
| Comfort+ | 4.0+ | from 85% | worth $50,000+ or from the list | $5,000 | x2.0 | $10,000 | 2 |
| Business | 4.5+ | from 95% | from the list only | $10,000 | x3.0 | $15,000 | 1 |

- **Car condition** is the worst of the car's body, engine and overall health. It is checked when you take an
  order. Repair the car if the order is refused.
- **The list**: models an admin added for the tariff (shown as "Vehicles on the list"). On some servers whole
  catalog categories join it.
- Higher tariffs also carry safer clients (lower robbery chance).

### Buying and switching

To buy a tariff, sit in a car that fits it, with the required rating, and press **Switch to this tariff**. The
fee is taken from your **bank** once and isn't refunded.

A bought tariff stays yours. Pressing **Choose** on a bought one is free. Before every order the tariff is
picked by the car: the chosen one if the car fits it, otherwise the best bought tariff the car fits (Economy
at worst). So a Business driver in a cheap car works on Economy and gets Business back in the Business car.

The tariff cards show **Your tariff**, **Chosen** and **Bought**. Requirements you don't meet are red. The
**Tariff history** list below shows every change and its reason.

### Losing a tariff

When your average rating falls below a bought tariff's threshold, you lose that tariff (and every bought
tariff above it): "Rating fell to …: lost …". Buy it again when the rating is back. The **Summary** page shows
the threshold of your highest bought tariff ("Tariff threshold").

### Business: the door ritual

Business passengers wait for you to open the door, and they always ride alone.

1. At the pickup press **[E] Call the passenger**, then get out.
2. Walk to a passenger door and press **[E] Open the door**. The passenger gets in.
3. Close the door (**[E] Close the door**) and get back behind the wheel. You have `30` s for this.
4. At the drop-off get out and open the passenger's door (**[E] Open the door**). The passenger gets out.
5. Step away from the door (or get back in) and press **[E] Drop off the passenger** to finish the trip and get
   paid.

Vanilla F at an occupied door would drag the passenger out, so it's blocked at that door.

<!-- screenshot: driver standing at the open rear door of a business car, "[E] Close the door" prompt -->

## Robbery

A client may rob you if you carry valuables. By default only cash counts, and only from `$1000` in your
pockets. The chance is small (0.3% at $1000, up to 1%) and changes with the tariff (lower on higher tariffs)
and at night (×1.5, 22:00–05:00), never above 25%. After a robbery you can't be robbed again for `20` min.
Groups are never robbed. Your server may add items as valuables.

Two kinds:

- **At the pickup (30%).** The client walks up and demands a valuable: "[E] give it, refuse and he attacks
  (10 s)". He may hold a pistol, a knife or nothing. Press **E** (or the horn) to hand over a quarter of your
  cash. Not answering, or driving off, is a refusal: he attacks.
- **At the drop-off (70%).** The client rides to the drop-off, snatches a quarter of your cash and runs. No fare,
  no rating. Kill the robber, walk up to the body and use **Take the stolen goods**. After `180` s, or once you
  are `150` m away, the loot is gone.

A robbery takes you off the line; your streak is kept. By default fighting the robber gives no wanted level.
The trip is listed as "Robbery" in **Trips** and doesn't count as failed.

## The meter for rides with players

For rides you agree on with other players outside the app. On **Summary**, card **Meter for rides with
players**, press **Show the meter**, then **Start the meter**. It counts distance in straight segments at
`$100` per mile (`Config.Meter.pricePerMile`). Starting again resets it. It only shows a number: no money is
moved, settle with the passenger yourselves. It hides when you leave the car. NPC orders and app rides run the
meter on their own.

## Player rides (Call a taxi)

### As a passenger

Open **Call a taxi**: in the phone app, with `/taxicall` (`Config.Rides.command`), or in the tablet if you
are a driver.

<!-- screenshot: the "Call a taxi" page with From, To, tariffs and payment -->

1. **From**: **My position** or **Map waypoint**. A pickup farther than `50` m from you asks to confirm.
2. **To**: **Map waypoint** (set it in Esc → Map first), **Popular places**, **Recent**. The two points must be
   at least `50` m apart.
3. **Tariffs**: **Fastest** (any tariff) or the tariffs you want. Each shows a "from" price; the exact price
   depends on the driver's car and is fixed when a driver accepts.
4. **Payment**: **Cash** or **Card**. You can switch it during the ride.
5. Press **Call a taxi**.

Drivers on the line are asked one by one, nearest first, `12` s each. If nobody accepts, the app asks again in
`30` s. **Cancel the search** is free.

When a driver accepts you see the name, phone (with **Copy**), plate, car, rating, tariff and the price. The
distance updates every `3` s; closer than `1000` m the cab shows on your minimap.

- **Cancel for free** for `30` s after the driver accepted. After that, **Cancel** costs `$500` (or what you
  have), paid to the driver.
- If the driver doesn't pick you up within `10` min, the next driver is searched.

Walk up to the cab and press **[E] Get in the taxi**. During the ride:

- Thrown out of the cab: you have `60` s to get back in, or the ride ends.
- Getting out yourself: you pay for the part of the way already driven.
- The driver leaves the wheel for `60` s, dies, goes offline or the cab is gone: the ride ends free.

At the destination the price is taken from the account you chose (cash or card) only, never from the other
one. If it doesn't hold enough, the driver decides within `60` s: take what you have, or let you go.

After a completed ride you can rate the driver (1–5 stars), add a tip (0, 5, 10 or 15% of what you paid) and a
comment (up to 300 characters), or press **Skip**. A tip reaches the driver only if they are online.

If you died during the ride, the result screen has **Complain about the driver**. An admin reviews it.

### As a driver

Player ride offers come only while you are **on the line**, in a car that fits one of the tariffs the passenger
chose. An offer card shows the distance to the pickup, the trip length, the price and the payment.

- Press **Y** within `12` s to accept ("Taxi: accept a player's ride" in key bindings). Not pressing declines.
  A decline key exists but is unbound by default.
- An NPC client who isn't aboard yet is dropped without a penalty. With an NPC passenger aboard you finish that
  trip first (the pickup distance shows `~`).
- No offers while you drive a group.

After accepting, the pickup is on your GPS and the passenger sees your car. **Drop the ride** gives it back
before the passenger gets in, without a penalty. Going off duty or not arriving within `10` min also passes
it to another driver.

Drive the passenger to the destination, stop within `50` m and press **[E] Finish the ride**. You get the
price minus the depot commission (rented cabs). Cash payments go to your cash, card payments to your bank.

Player rides have a fixed price: no tariff payout cap, no time of day or streak bonus, no collision or damage
rating. Your rating comes from the passenger's stars.

If the passenger paid less than the price, open the trip receipt in **Trips** and press **Complain about the
passenger**. An admin can pay you the rest or take it from the passenger.

## Tablet pages

### Summary

- **Rating** with the number of ratings and your tariff threshold.
- **Tariff** with all-time earnings and trips on this tariff. Tap it to open the tariffs.
- **Today**, **7 days**, **30 days**, **All time**: Earned, Trips, Average fare, Tips, Miles.
- Chart: **Earnings** and **Trips** per day for the last `14` days (`Config.Tablet.chartDays`), **Rating**:
  your last 50 trip ratings with the tariff threshold line.
- **Meter for rides with players**.

<!-- screenshot: Summary page -->

### Trips

All your trips, newest first, 20 at a time (**Show more**). Legs of one group are joined. Each row shows the
tariff, miles, rating and the total or a status: **Completed**, **Failed**, **Cancelled**, **Robbery**. Player
rides are marked "player".

Tap a trip for its receipt: date, tariff, car, passenger type, distance, per-mile price, meter fare, tariff
bonus, hurry bonus or cut, payout cap, time of day bonus, streak bonus, boosts, depot commission, tip, total,
the trip rating and why points were lost.

<!-- screenshot: a receipt of a group leg with a hurry bonus and a streak bonus -->

### Events & rewards

Three tabs: **Tasks**, **Challenges**, **Rewards**. Admins create tasks and challenges; the page is empty until
they do.

- **Tasks** are personal and have no end. Each task has 1–5 goals; reach all of them to get the reward. You count
  from the moment the task appeared; older trips don't count. A repeatable task starts over after each reward.
- **Challenges** are contests over a period. The card shows what is compared, the conditions to be counted, the
  period, the rewards and your place. The board is refreshed every `5` min. You get notifications when a
  challenge is announced, starts and ends.
- **Rewards** is your inbox. Rewards wait there, also when you were offline. If a reward has several options,
  pick one and press **Claim**. Possible rewards: money, an item, a tariff unlock, free cancels, a boost for N
  trips (+% tips, +$ per trip, extra allowed collisions). A tariff reward needs the tariff's rating and waits
  until you have it. A full inventory means "claim later". **Decline** removes a reward for good.
  **Active boosts** shows how many trips each boost has left.

### Leaderboard

Open to everyone. Categories: **Trips**, **Earned**, **Streak**, **Rating**, **Distance**, **Tips**, **Best
trip**. Tabs **Summary** and **List**; tap a driver for details. The board is a snapshot rebuilt every `60`
min, so a new trip shows up later. You appear after your first completed trip. The rating board needs at least
50, 200 or 1000 ratings for its columns.

### Settings → Points

Pickup points are where clients wait and get out.

- **Show points around me**: yellow markers within 100 m.
- **Propose a point**: stand where a passenger can wait comfortably, add a comment and **Send**. A point can't be
  closer than `60` m to another point or to another pending proposal. You can have 5 proposals waiting.
- **Report a point**: pick the point (**The one I stand on**, **Pickup of the last order**, **Drop-off of the
  last order**) and the reason (**Can't drive up to it**, **Passenger gets stuck**, **Bad place**, **Other**).
- **My requests**: your last 20 requests with **Pending**, **Accepted** or **Rejected**. You get a
  notification when an admin decides.

### Settings → Interface

Saved on your PC only.

- **Tablet**: **Size** 60–140% (not shown in the phone app).
- **Meter**: **View** **Full** or **Compact**, **Size** 60–160%, **Horizontal position**, **Vertical position**.
  The meter is shown on screen while this page is open.
- **Reset to defaults**.

## Commands and keys

| Command / key | What it does |
|---|---|
| `/taxi`, **F6** | Tablet (or menus if the tablet is off) |
| `/taxitablet` | Toggles the tablet |
| `/taximenu` | ox_lib menus |
| `/taxicall` | "Call a taxi" page |
| **Y** | Accept a player ride offer |
| **E** | Call / drop off the passenger, doors on Business, hand over to a robber, talk to the operator without a target script |
| `/taxiorder` | Go on / leave the line; only if the server set `Config.OrderKey` |
