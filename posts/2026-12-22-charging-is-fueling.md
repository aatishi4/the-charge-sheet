---
title: Charging is fueling. Tax it like fueling.
description: Minnesota taxes fast charging 5 cents a kWh, Uber drivers get 40% off at Electrify America, and batteries get pricier as grid markets open.
date: 2026-12-22
publish: 2026-12-22T07:00:00-06:00
tags: [taxes, policy, pricing, ride-hail, fleet, storage, grid]
kind: weekly
---

Three things from mid-December worth your time, and one thing I would do about them.

## 1. Minnesota will tax charging like gasoline

Starting **July 1, 2027**, anyone selling electricity at a public charger in Minnesota needs a license from the Department of Revenue and owes **5 cents per kWh**, filed monthly ([Minn. Stat. 296A.075](https://www.revisor.mn.gov/statutes/2025/cite/296A.075), [Minnesota Revenue](https://www.lcc.mn.gov/evfwg/meetings/20251120/Overview%20of%20Electricity%20as%20Vehicle%20Fuel%20Tax%2011_20_2025%20D.pdf)). Home charging is exempt, and so are stations under **50 kW** and stations that don't charge for the power. Chargers that were running before October 2023 and can't meter energy get a pass through 2031. Everything new has to bill by the kWh.

Minnesota isn't first. It's the tenth state with a charging tax, and at 5 cents it has the highest flat rate. Most of the others charge 2.6 to 3 cents, and Utah takes 12.5% of whatever the station charges ([ARTBA's Transportation Investment Advocacy Center](https://transportationinvestment.org/wp-content/uploads/2025/09/EV_Charging_Station_Fees_2025.pdf)).

{{art charging-tax-by-state | State taxes on public EV charging, in cents per kWh: Minnesota 5.0 from July 2027; Oklahoma, Montana, Wisconsin and Nebraska 3.0; Iowa 2.6. Utah charges 12.5% of the station's price instead. Sources: [Minn. Stat. 296A.075](https://www.revisor.mn.gov/statutes/2025/cite/296A.075), [ARTBA TIAC, 2025](https://transportationinvestment.org/wp-content/uploads/2025/09/EV_Charging_Station_Fees_2025.pdf).}}

**Why it matters:** EV charging is fueling, and fueling shouldn't be treated any differently than it always has been. Minnesota's rate is high, but the margins on electricity are also high compared with gas, so it doesn't concern me much. What matters for an operator is transparency: make the split between the tax and the base rate obvious. Most of this happens on a screen, so your signage, the price on the charger and whatever your OCPP backend displays all need to show it. I wouldn't design around it with sub-50 kW chargers or free-with-purchase charging. I'd treat it like any other cost of goods and price it in. At the end of the day, charging is a business.

## 2. Uber is buying its drivers a discount at Electrify America

On December 10, Uber launched Charge with Uber. Drivers in Los Angeles, San Francisco and San Diego can find, start and pay for Electrify America fast charging inside the Uber Driver app. Uber says they save **over 40%**, depending on the station and the time of day, and that more cities are coming. It doesn't say who pays for the discount ([Uber](https://www.uber.com/us/en/newsroom/introducing-charge-with-uber/)).

The same day, Voltera, which builds charging hubs for ride-hail and robotaxi fleets and is backed by EQT and BlackRock's Global Infrastructure Partners, said it opened **12 hubs** this year. It now runs **822 stalls** and more than **86 MW** ([Voltera](https://www.businesswire.com/news/home/20261210687700/en/Voltera-Opens-12-Charging-Hubs-for-Electric-Ride-Hail-Robotaxi-Fleets-in-2026)).

**Why it matters:** deals like Uber's will help get more drivers to go electric. They'll also cause disruption at Electrify America stations. If I'm honest, this is closer to a hotel selling its empty off-peak rooms to Expedia than to anything worse. But at the end of the day it leads to congestion, so it needs proper planning, and I want to see how Electrify America's stations react. It also reinforces the need for charging that's more distributed, more diverse and friendlier, built for what's actually needed.

## 3. Batteries got pricier just as a new revenue door opened

BNEF's annual survey says battery pack prices rose **5%** to $117/kWh in 2026, only the second increase since it started tracking in 2010. North American packs rose **16%** to $145/kWh, and stationary storage racks rose 23% ([BNEF](https://about.bnef.com/insights/clean-transport/battery-pack-prices-rise-5-to-117-per-kilowatt-hour-as-storage-demand-and-policy-changes-push-up-costs-bloombergnef/)).

Meanwhile, Section 2108 of the federal permitting law signed in early December (BAAJA) tells every federally regulated grid operator to let distributed resources, EV chargers and batteries included, sell into wholesale energy, capacity and ancillary markets. The floor is 5 kW per device and 100 kW per aggregated group, dispatchable within 15 minutes. The rules are due within 18 months, around mid-2028 ([Canary Media](https://canarymedia.com/articles/virtual-power-plants/vpps-new-permitting-law), [Latitude Media](https://www.latitudemedia.com/news/distributed-energys-baaja-boost/)).

**Why it matters:** batteries need to go where they make sense: reducing demand, leveraging subsidies, things like that. Anywhere else they don't make sense, and that's why you don't see batteries everywhere. That said, I think grid services will pay for it. Wholesale market money will help justify batteries further, and with what EV charging needs, we need to fortify the grid with energy storage. This is encouraging. It leads to a more distributed, stronger grid, but it will take time. For now, nothing changes in how you build out chargers. If a battery gets you a better cost of goods or a better ROI, do it. If it doesn't, don't.

## What I'd do

If you run fast chargers in Minnesota, or plan to, set up your backend before July 2027 so the tax and the base rate show separately on the screen, the receipt and the sign. Then price the 5 cents into your cost of goods like any other line. Don't redesign the site to dodge it.

## History rhymes

Oregon passed the country's first gas tax on February 25, 1919: one cent a gallon, to pay for roads ([Oregon DOT](https://www.oregon.gov/odot/ftg/pages/about-us.aspx)). Colorado followed that April ([Oregon Statesman, 1929](https://oregonnews.uoregon.edu/lccn/sn85042470/1929-08-25/ed-1/seq-12/)). By 1929 every state had one, and Congress added a federal penny in 1932 ([FHWA](https://www.fhwa.dot.gov/ohim/summary95/text/mf.html)). The tax followed the cars, and people kept buying gas. Charging is getting the same treatment, one state at a time.

For what goes into a price per kWh, see the [business model guide](/ev-charging-business-model/) and the [site planner](/ev-charging-site-planner/). For what your backend can show drivers, see the [software and OCPP guide](/ev-charging-software-ocpp/). For where a battery pays, see the [battery storage guide](/battery-storage-ev-charging/). On fleets as a new kind of tenant, see [Robotaxis are a new kind of tenant](/blog/robotaxis-are-a-new-tenant/).
