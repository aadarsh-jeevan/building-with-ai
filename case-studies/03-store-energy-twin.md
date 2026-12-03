# 3. Store Energy Twin: field experience turned into a live energy model

**Result:** an hour-by-hour energy model of stores and gyms across 9 Indian cities, live in any browser. → [Try it](https://aadarsh-jeevan.github.io/store-energy-twin/) · [Repo](https://github.com/aadarsh-jeevan/store-energy-twin)

**Skills shown:** turning domain expertise into a working model · iterative review · stating assumptions · building a usable interface with AI

## The problem

From years of energy work across 100+ retail stores, I know where a store's bill goes: HVAC running before opening, set-points too low, filters nobody cleans, contract demand nobody watches. That knowledge lived in my head and in site visits. I wanted a tool anyone could use to see it, and a teaching tool for students.

## What I directed AI to build

- A physics-based hourly model: weather for 9 cities, heat from people, lighting, sun, walls and doors, fresh air and CO₂, and plant efficiency in heat.
- **Eight fixes to toggle** and a ranked "what each fix is worth" chart.
- **HVAC maintenance as money,** added at my request in v0.3: breakdown-only against preventive against preventive with EMS alerts, with faults and a refrigerant leak through the year.
- **Contract demand and alarms,** also from my field experience: a 90% demand alarm with load shedding, and the seven EMS alarms a manager would actually act on.

## How I checked it

- **Three versions, each reviewed against field reality.** Example: the model put HVAC at 66–74% of a flagship's energy, while my field figure is 75–80%. That gap is stated openly as a calibration item, not hidden.
- **Every number is a public benchmark or a marked assumption.** Before publishing, a scan removed a store-format name that traced back to a former employer.
- **Reference results** are rerun after every change, to catch regressions.

## Why it matters for AI work

Domain experts are the bottleneck in useful AI tools. This shows the loop: expert knowledge in, AI builds, the expert reviews, then ship and state the limits.
