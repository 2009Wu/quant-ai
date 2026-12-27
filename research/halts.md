[Quant AI](../README.md) / Research notes / Historical data

# Why can a 15-minute halt leave 14 missing bars?

**A rule that requires a price record for every minute can quietly remove days of extreme market stress from a study.** We found this problem while checking timestamps, before scoring any forecasts.

## Count the minutes at the edges

A one-minute bar summarizes trading during a minute on the clock. Imagine trading stops at 10:00:20 and resumes at 10:15:20. The pause lasts exactly 15 minutes and touches 16 clock minutes.

| Minute starting at | Time outside the halt | What could appear in the record |
| --- | ---: | --- |
| 10:00 | 20 seconds | A bar from trades before the halt |
| 10:01 through 10:14 | Zero in each of 14 minutes | A gap covering all 14 minutes |
| 10:15 | 40 seconds | A bar from trades after the halt |

The two bars at the edges can exist even though trading was possible for only part of each minute.

## What we found in the archive

We compared timestamps in selected historical sessions with the times when market-wide halts and reopening auctions began. The [Market-Wide Circuit Breaker Working Group report, pages 5–6](https://www.nyse.com/publicdocs/nyse/markets/nyse/Report_of_the_Market-Wide_Circuit_Breaker_Working_Group.pdf#page=5) gives both times for each halt.

Every missing bar lined up with a minute entirely inside a documented halt. Both edge minutes had records in every case. The pattern is consistent with a market interruption. It does not establish that the feed captured every eligible trade.

## When did trading actually resume?

The auction start tells us when the reopening process began. The [working group also describes how some exchanges could extend auctions](https://www.nyse.com/publicdocs/nyse/markets/nyse/Report_of_the_Market-Wide_Circuit_Breaker_Working_Group.pdf#page=32). A bar in that minute cannot tell us the exact second a particular security resumed trading or whether it stayed open afterward.

That distinction matters even for a forecast made much later. Its entire forecast window can have records while an earlier gap still affects the volatility estimate used to make the forecast.

## Why we stopped

Our original study required a bar for every scheduled minute. Every session we checked failed that rule. If we simply dropped those days, the remaining sample could underrepresent periods of severe market stress. Carrying the last price forward would make a period without an observation look like a measured period of zero movement.

We stopped before scoring. Our follow-up review considered measuring price changes only within verified stretches of continuous trading. That would leave out any jump from the last price before a halt to the first price after it. The resulting estimate would describe activity during those stretches and could understate risk across the full day.

The proposal remains untested. We would first need trading-status records for the security itself.

*This internal review examined timestamps on days selected because of known halts. It cannot tell us how common gaps are on ordinary days or how a different rule would affect forecast accuracy. The underlying records remain private, which limits independent reproduction.*

---

[Next note · Can a correction change the past?](hindsight.md)  
[Research decisions](../DECISIONS.md) · [All research notes](../README.md#research-collection)
