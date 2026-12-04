---
title: "Locate your linehaul terminals and spot destinations"
slug: "locate-linehaul-terminals-and-spot-destinations"
tags: [Trucks & Locations, ELD]
summary: "Why HaldiTech needs map coordinates for every terminal and spot, how HaLDi estimates them from your ELD, and how to check and fix them with the Locator and the Locate dialog."
published: false
---

# Locate your linehaul terminals and spot destinations

Your FedEx settlement says where each trip went by **terminal number** and **spot (AVR) number**. It doesn't say *where on the map* those places are. HaldiTech needs that: a latitude and longitude for every terminal and spot your trucks are paid to visit.

This article explains why the locations matter, how HaLDi estimates them for you, and how to check and fix them in a few clicks.

> **Who can use this**
> - You need the **Edit Drivers, Trucks, and Locations** permission and an **IVMR plan or higher**.
> - HaLDi's location estimates, the ELD stops and the Locate tools need an active **Motive** or **Trimble** connection. Without one you can still type coordinates in by hand (see [Enter coordinates by hand](#enter-coordinates-by-hand)).

## Why locations matter

Your ELD records where each truck *is*: its GPS position every few seconds. HaldiTech turns those positions into trips by checking when a truck stops at a known place. A stop counts as "at" a terminal or spot when it's within about **500 meters (a third of a mile)** of the coordinates on file. When a place has no coordinates, or the wrong ones, HaldiTech can't see trucks arrive there.

That affects:

- **ELD reconciliation.** The [ELD Reconciliation tab](/support/eld-reconciliation-tab) matches what FedEx paid against what your trucks actually drove. It finds unpaid trips and miles that don't add up. A trip to a spot with no location can only be matched loosely, by miles, and a terminal in the wrong place can make paid trips look undriven.
- **IVMRs.** Arrivals and departures at your terminals come from these coordinates.
- **Reporting.** Truck legs, lane and stop reports, HaLDi's answers about a terminal or spot, and the revenue estimates for unpaid driving all build on them.

## How HaLDi estimates locations

Most spots have never had coordinates: FedEx doesn't send them, and many have no street address on file. So HaLDi works them out from your ELD data.

Settlements have dates but no times, so HaLDi can't match one trip to one stop. Instead it looks at all the days your trucks were paid for a place, and finds the **stop that keeps turning up on those days and rarely on other days**. It also checks the distance against the miles FedEx paid. Each estimate gets a grade:

- **High:** several visits from more than one truck agree, the paid miles fit, and there's no close runner-up.
- **Medium:** a consistent pattern, but less evidence.
- **Low:** a guess from a few visits. Check it before you use it.

**Every week HaLDi re-estimates the places you've been paid for** and fills in High and Medium estimates automatically. It never moves coordinates that are **locked**. Anything you type in by hand is locked.

**The estimates are good, but not perfect.** They struggle with:

- **Spots on fixed routes.** If one truck runs the same two or three spots together every day, the dates can't tell them apart.
- **Spots right next to a terminal or another spot.**
- **Places you're rarely paid for.** There isn't enough history.
- **Big sites.** The estimate is where trucks park, which can be a dock or a yard around the back. That's actually what you want, but it may not match the street address.

That's why HaldiTech gives you tools to review and correct them.

## Find the places that need attention

The **Destinations** menu has three pages:

- **Linehaul Terminals** and **Spot Destinations:** every place on file, as cards or a list.
- **Locator:** only the places that need a location.

On the terminal and spot pages, each card's pin is colored by its position:

- **Green:** located.
- **Red:** may be wrong. HaLDi's latest Medium or High estimate is more than 500 m from the coordinates on file.
- **Grey:** not located.

Use the **Position** filter to show only one of these.

![Destinations → Spot Destinations, with green pins on the spots that are located and grey on the rest](img-1.png)

**Destinations → Locator** is the shortcut. It lists only the terminals and spots you were paid for in the **last 13 weeks** that are **not located**, **may be located wrong**, or (for terminals) are **farther from the other end of their linehauls than FedEx pays**. The busiest places come first, so work from the top. Each card shows how many paid visits it had and when it was last paid.

![Destinations → Locator: the paid places that still need a location, busiest first](img-2.png)

You can also add the **Destinations to Locate** tile to your dashboard (under Operational Alerts). It lists the same places for the dashboard's period.

## Locate a place

Click a card on the Locator (or a row on the dashboard tile) to open the **Locate** dialog. It reads where your trucks stopped and asks HaLDi for a fresh estimate, which can take a few seconds.

![The Locate dialog: the map, HaLDi's estimate below it, and the Dwells tab listing where the paid trucks stopped](img-3.png)

The dialog has:

- **The header:** what FedEx paid for the place. For a spot, that's the round trip and the miles each way.
- **The map:** HaLDi's estimate, the numbered ELD stops, and the trucks' **domicile** (for a spot) or the **other end** of the linehaul (for a terminal). The coordinates you'll save are shown in green in the top-left corner. **Road map / Satellite** switches the view.
- **HaLDi's estimate**, with its grade and how close it is to an ELD stop. The ⓘ icon explains how it was worked out. **Estimate now** runs it again.
- **Tabs on the right** for the ways to pick a location, described below.

When the dialog opens, **HaLDi's estimate is already selected**. If it looks right, just click **Save**.

### Dwells: where the trucks actually stopped

The **Dwells** tab lists the places where trucks paid for this destination stopped, over the last 5 days they were paid there. Each row shows:

- the usual arrival time, how long they stayed, and the straight-line miles from the domicile;
- **N of 5 days**: how often a truck stopped there. Stops seen on fewer than half the days are faded;
- **fits Spot …**: the stop's distance matches the miles FedEx paid for that spot;
- **near …**: a known terminal or spot already sits there.

A good candidate is a stop seen on most days, that fits the paid miles, and isn't **near** a terminal. A stop near your home terminal is usually the yard, not the spot.

Click a row to zoom the map to it and select it. Zoom in on satellite and you can usually see exactly where trucks park:

![Dwell 11 selected: the trucks' stop and HaLDi's estimate sit on the loading dock behind the building](img-4.png)

You can also **click anywhere on the map** to drop a pin there, for example on the right dock door.

### Search: look the place up by name

The **Search** tab runs a maps search near the trucks' area. It starts with the spot's site name (or the terminal's address). Type a different name or address and press **Enter** to search again. Results are lettered on the map. If a result is close to an ELD stop, it says so (for example, *ELD stop 11 (2 of 5 days) 322 m away*), which is a good sign you have the right place.

![The Search tab: result A is the business, 322 m from the ELD stop where trucks park](img-5.png)

> **Tip:** A search result is the business's street address. Trucks often load at a dock some distance away. When the search and the dwells point to the same site, choose the **dwell** (where trucks actually stop) over the street address.

### Legs: the truck's route on a paid day

When you open the Locate dialog from the [ELD Reconciliation tab](/support/eld-reconciliation-tab), there's also a **Legs** tab. It shows that truck's driving on the day it was paid for the place, one color per leg, drawn on the roads. The leg that should have gone to the place is shown alone; click **Show all** to see the whole day, or pick another paid day from the date list. The turnaround point of an out-and-back leg is usually the spot.

![The Legs tab from an ELD Reconciliation card: a 39-mile out-and-back from Jackson, matching the 37 paid miles, turning around at HaLDi's estimate](img-6.png)

### Save

Once the location you want is selected (shown in green at the top-left of the map), click **Save**. Then:

- The place is marked as located (green pin) and drops off the Locator.
- HaldiTech **rebuilds the ELD legs** of the trucks paid there, so the ELD Reconciliation tab and reports pick up the new location. When you save from the ELD Reconciliation tab this happens right away. Otherwise it happens the next time you open the tab, or within about 15 minutes. If a settlement's numbers don't change, click **Recalculate ELD legs** on its ELD Reconciliation tab.
- If the place was **locked**, it stays locked. If it wasn't, HaLDi's weekly estimate may still fine-tune it. To keep it exactly where you put it, click **Lock coordinates** on its details page.

> **Check your work.** After you locate a place, open the latest settlement's **ELD Reconciliation** tab. If that place still shows as **Probably geolocated wrong**, no truck stopped within 500 m of it all week. Open it again and try a different dwell.

## Locked or managed by HaLDi

Each location is either **locked** or **managed by HaLDi**:

- **Locked:** HaLDi's weekly estimate never changes it. Coordinates you type in by hand are locked, and so are locations that were on file before HaLDi started estimating.
- **Managed by HaLDi:** the weekly estimate can fill it in or improve it.

For contractors with Motive or Trimble, a terminal's or spot's details page has a **Locate** button that opens the same dialog. It also has **Lock coordinates** and **Let HaLDi estimate** buttons. **Let HaLDi estimate** unlocks the location so the next Medium or High estimate can replace it.

If a locked terminal's trucks consistently stop somewhere else, the details page warns you, and the ELD Reconciliation tab lists it as **Locked off its yard**. HaLDi won't move a locked location, so use **Locate** to take the estimate.

## Enter coordinates by hand

If you already know the exact coordinates:

1. Open **Destinations → Spot Destinations** (or **Linehaul Terminals**) and switch to **List** view.
2. Click the **globe** icon on the row.
3. Enter the **Latitude** and **Longitude** and click **Save**.

Coordinates entered this way are locked. You can also double-click a row to edit its address. A new address is looked up on the map, unless the coordinates are locked.

## Questions

If a place won't locate, or you're not sure which stop is right, email [support@halditech.com](mailto:support@halditech.com) with the terminal or spot number.
