# 2. Follow the Sun: an engineering design that AI simulation fixed before a part was bought

**Result:** a solar monitoring and O&M training kit, with device spec, circuit, parts list, year-long simulator and print-ready 3D parts. The simulation changed the design before any money was spent. → [Repo](https://github.com/aadarsh-jeevan/follow-the-sun)

**Skills shown:** domain-expert prompting · engineering verification · simulation · cross-checking two models · datasheet and supplier checks · 3D design (OpenSCAD)

## The problem

Engineering graduates know solar theory but not the job. I wanted a small, safe solar station that students can predict, measure, break and cost. It had to work every night, stay low-voltage, and cost what a college can pay.

## What I directed AI to build

- A **device spec and circuit** from my design decisions: a battery system rather than resistor-only, three measuring points, fusing and isolation.
- A **parts list** priced on Indian supplier pages.
- A **year-long simulation**: a panel model fitted to a real datasheet, run on 2025 NASA weather for Bengaluru, with the battery, controller, lamp, logger and each sensor's limits.
- An **interactive version** that students can run in a browser.
- **Parametric 3D parts** in OpenSCAD, exported as print-ready files.

## How I checked it

- **Two models, one answer.** The interactive simulator (15-minute steps) was checked against the full Python model (5-minute steps). Bad nights matched within about 10% in every scenario.
- **Datasheets over listings.** A popular charge controller turned out to be the wrong type (common-positive), which would have broken the measurements. It was caught from the manual before buying.
- **Sensor limits were simulated too.** The default current shunt would have clipped 39% of the energy, and the light sensor would have saturated in half of daylight minutes. Both were fixed on paper.

## What the simulation found

The first design would have left the lamp dark on **116 nights a year**. Two cheap changes, a 3 W lamp and a logger that sleeps, took it to **0**. Without the model, that would have shown up months later, in front of students.

## Why it matters for AI work

AI did the heavy lifting: physics models, code, pricing and 3D geometry. The value came from knowing which questions to ask, which numbers to doubt, and checking every result against an independent source.
