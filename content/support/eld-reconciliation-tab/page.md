---
title: "Check a settlement against your ELD with the ELD Reconciliation tab"
slug: "eld-reconciliation-tab"
tags: [Settlements, ELD]
summary: "The settlement viewer's ELD Reconciliation tab matches what FedEx paid against what your trucks actually drove, so you can find unpaid trips, trips paid to the wrong truck and mileage gaps."
published: false
---

# Check a settlement against your ELD with the ELD Reconciliation tab

Your FedEx settlement says what you were **paid** for. Your ELD knows what your trucks actually **drove**. The **ELD Reconciliation** tab on the settlement viewer puts the two side by side, truck by truck and trip by trip.

It helps you:

- **Find driving you weren't paid for.** A trip on the ELD that no truck was paid for is often a broken leg or a missed payment. The tab estimates what it's worth and lets you raise an issue for it.
- **Catch trips paid to the wrong truck.** A trip one truck drove but another truck was paid for.
- **Spot mileage gaps.** Trucks that drove noticeably more miles than they were paid for.
- **See paid trips no ELD shows.** These are usually in your favor, but they can also point to a terminal or spot that's located wrong.

> **Who can use this**
> - The tab appears for contractors with a **Motive** integration.
> - Raising an issue from the tab needs a **Professional** or **Enterprise** subscription.
> - Locating places from the tab and **Recalculate ELD legs** need the **Edit Drivers, Trucks, and Locations** permission.

## Open the tab

Go to **Settlements**, open a settlement, and click the **ELD Reconciliation** tab. The match is worked out when the tab opens, which takes a few seconds. Nothing is saved: open it again later and you'll see the latest ELD data.

![The ELD Reconciliation tab: totals across the top, then one card per truck, worst matches first](img-1.png)

## How the matching works

**Paid** is every linehaul and spot on the settlement: its truck, date, trip number, terminals or spot number, and miles. Settlements have dates but **no times**.

**Driven** comes from your ELD. HaldiTech turns each truck's GPS positions into **legs**: terminal to terminal, terminal to spot, spot back to terminal. To know a truck was *at* a terminal or spot, it needs that place's map coordinates: a stop within about 500 m of them counts. Legs are rebuilt every 15 minutes as new driving comes in.

For each truck, HaldiTech then pairs paid trips with driven legs:

1. **Exact matches.** The same terminals (or the same spot) within a day of the paid date. Days run 6 AM to 6 AM, so an overnight linehaul dispatched in the evening still matches.
2. **Matches by miles.** When a terminal or spot **isn't located**, the ELD can't see the truck arrive there. A paid trip can still match driving on the same day whose miles agree within 15% (or 5 miles).
3. **Across trucks.** A paid trip nobody on that truck drove is checked against the other trucks' leftover driving: *Paid, driven by truck X* and *Driven, paid to truck X*.
4. **Last settlement.** Driving early in the week that was paid on the previous settlement is marked *Paid last settlement*, not *Driven, not paid*.

What's left over is **Paid, not driven** or **Driven, not paid**.

## Why locations matter here

The whole match depends on your terminals and spots having the **right coordinates**:

- A place with **no coordinates** is invisible to the ELD. Its trips can only match by miles, which is less certain.
- A place with **wrong coordinates** is worse. Trucks drive there but the ELD never sees them arrive, so paid trips look undriven and the real driving looks unpaid.

Under the totals, the tab tells you how much of this settlement depends on places that need attention, for example:

- **Not geolocated:** paid terminals and spots with no coordinates.
- **Probably geolocated wrong:** places with coordinates where no truck's ELD stopped all week.
- **Locked off its yard:** locked terminals whose trucks consistently stop somewhere else.
- **Sharing a location** and **Can't tell apart:** places sitting on top of each other.

Each card also lists that truck's **Not geolocated** places. **Fix these first.** Every place you locate turns uncertain matches into exact ones and clears false alarms.

**To fix them:**

- **Click a place on a truck card.** The Locate dialog opens with that truck's legs from the day it was paid there.
- **Click Which places** under the totals. The **Locator** opens, listing this settlement's problem places.

![Which places opens the Locator with this settlement's places: not located, or probably located wrong](img-2.png)

See [Locate your linehaul terminals and spot destinations](/support/locate-linehaul-terminals-and-spot-destinations) for how to use the Locate dialog.

**After you save a location**, HaldiTech rebuilds the ELD legs of the trucks paid there, then matches the settlement again. When you locate from a truck card, this happens right away. If you located places elsewhere, the tab rebuilds them when you open it and shows *Rebuilding ELD legs for N moved places…* in the bar at the top. **Recalculate ELD legs** rebuilds every truck's legs for the settlement week whenever you want, for example if the numbers haven't changed after you located a place.

![The bar at the top of the tab after a rebuild](img-3.png)

For example, this truck had one terminal that wasn't located, paid 10 times on the settlement. Before, it matched 18 of 20 paid trips and showed 7% more miles driven than paid. After the terminal was located, every trip matched and the miles agreed:

![Before: Some differences, with terminal 7953 not geolocated](img-4.png)

![After locating it: Agree, 20 of 20 paid trips matched](img-5.png)

## Read the totals

The tiles across the top add up the trucks currently shown. They follow the filter and search below them.

| Tile | What it means |
|---|---|
| **Paid** | Legs, miles and dollars on the settlement. |
| **Driven** | Legs and miles on the ELD, how the miles compare with paid, and an estimate of what that driving is worth. |
| **Matched** | Paid legs matched to driving, and how many of them were matched by miles. |
| **Driven, not paid** (red) | Driving no truck was paid for, with an estimate of the pay you missed. Short round trips (fuel, the shop) aren't counted here. |
| **Driven, paid to another truck** / **Paid, driven by another truck** (amber) | Trips the settlement paid to a different truck than the one that drove them. |
| **Paid, not driven** (green) | Trips paid that no truck's ELD shows. Good for you, unless a place is located wrong. |

## Read the truck cards

Each card is one truck. Its color says how well paid and driven agree:

- **Green (Agree):** every run the truck drove was paid, and it drove no more than 3% more miles than it was paid for.
- **Amber (Some differences):** one of those two is off.
- **Red (Disagree):** both are off.
- **Grey:** **No ELD data** for the truck that week, or **Not on settlement** (the ELD shows driving by a truck the settlement didn't pay).

A **run** is everything a truck drove from leaving one terminal to arriving at the next, spots included. Being paid for *more* miles than the truck drove doesn't count against it. FedEx's miles are often longer than the road the ELD saw.

![A green card: runs and miles agree](img-6.png)

![An amber card: every run was paid, but the truck drove 5% more miles than it was paid for](img-7.png)

Each card shows legs, runs, miles and dollars **paid / driven**, how many paid trips matched, and the counts of **Driven, not paid** and **Paid, not driven**. A short line at the bottom says what's off.

**Filter and sort:**

- The buttons above the cards (**Disagree**, **Some differences**, **Agree**, **No ELD data**, **Not on settlement**) show one group, with counts.
- **Sort** by **Worst match first**, **Truck**, **Most driven, not paid** or **Biggest miles gap**.
- **Search** by truck number or driver.

## Read a truck's trips

Click a card to see that truck's trips one by one. The tiles at the top now cover just this truck; **All trucks** takes you back.

![A truck's trips: driven on the left, paid on the right, matched across the middle](img-8.png)

- **Driven (local time)** and **Driven mi** on the left are what the ELD shows. Times are local to each place.
- **Match** is the result for the row.
- **Paid date**, **Paid** (terminals or spot, and trip number) and **Paid mi** on the right are what the settlement paid.
- **Amount** is the settlement's pay for a **Paid, not driven** row. For a **Driven, not paid** row it's an estimate from recent paid trips on the same lane or to the same spot (hover over it to see how it was worked out).
- **Note** explains the row, for example *Spot 88 isn't geolocated (paid 13 mi, driven 13 mi)* or *Terminal 0774 may be geolocated wrong*.
- **Issue** shows a broken-leg issue already raised for the driving, or a **Create issue** button.

| Match | Meaning |
|---|---|
| **Matched** | The same places, within a day of the paid date. |
| **Matched by miles** | A place isn't located, but the day's driving and paid miles agree. Locate the place to make it exact. |
| **Paid last settlement** | Driving this week that the previous settlement paid. |
| **Paid, not driven** | Paid, but no truck's ELD shows it. Check the note: a place located wrong is a common cause. |
| **Driven, not paid** | Driven, and no truck was paid for it. This is the one to look into. |
| **Driven, paid to truck X** / **Paid, driven by truck X** | Another truck was paid for this trip, or drove it. |
| **Round trip** | A short out-and-back to the same place (fuel, the shop). Not counted. |
| **Driven, not paid · ignored by rule** | Unpaid driving that matches one of your Revenue Finder rules. Not counted. |

When a run has several rows (terminal → spot → spot → terminal), they're grouped under a header with the run's total miles driven and paid.

![Unlocated spots matched by miles, next to a spot that's now located and matches exactly](img-9.png)

### See the drive on a map

Click the **map** icon next to any driven leg to see the truck's GPS breadcrumbs for it. The map shows the route, numbered **dwells** (where it stopped and for how long), and the known terminals and spots within a mile. It's the quickest way to see where a truck really went, or where it sat.

![The breadcrumb map for a driven leg: the route, the truck's dwells and the terminals along the way](img-10.png)

### Raise an issue for unpaid driving

On a **Driven, not paid** row, click **Create issue** to raise an **ELD Broken Leg**. It shows up on the settlement's **Issues** tab and under **Revenue Finder → Revenue Issues**, and is processed and reported like any other broken leg: the miles driven, the estimated amount, and the paid trips before and after it. If the Revenue Finder already raised a broken leg for the same driving, the **Issue** column links to it instead.

## Tips

- **Locate places first.** Most red cards on a new account come from terminals and spots that aren't located. Work through **Which places**, then come back.
- **Sort by Most driven, not paid** to see where the money is.
- **Check the note on Paid, not driven rows.** Many of them come from a place located wrong, not missed driving.
- **Re-check after a few days.** ELD data can arrive late. Open the tab again, or click **Recalculate ELD legs**.

If something on the tab doesn't look right, email [support@halditech.com](mailto:support@halditech.com) with the settlement date and truck number.
