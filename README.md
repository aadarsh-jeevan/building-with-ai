# Building with AI

**How I use AI to build real things, and how I check that they're right.**

I'm Aadarsh, an electrical and automation engineer in Bengaluru with about 7 years in energy auditing, automation and IoT energy monitoring. I don't come from a software background. Over the last year I've used AI (mostly Claude, with Gemini as a second opinion) to build working systems: databases, simulators, live models, 3D parts and a comic universe.

These case studies show what I built, how I directed the AI, and above all **how I verified the output**, because that's where AI work succeeds or fails.

## Case studies

| # | Case study | What it shows |
| --- | --- | --- |
| 1 | [A verified travel-place database](case-studies/01-verified-place-repository.md): 3,400+ places, two AI models, a human in the loop | AI output evaluation · cross-model adjudication · data validation · SQL |
| 2 | [Follow the Sun](case-studies/02-follow-the-sun.md): a solar training kit that simulation fixed before a part was bought | Domain-expert prompting · engineering verification · simulation · 3D design |
| 3 | [Store Energy Twin](case-studies/03-store-energy-twin.md): field experience turned into a live energy model | Expertise into a tool · iterative review · stated assumptions |
| 4 | [Keeping 17 characters consistent](case-studies/04-character-consistency.md) across AI-generated comics | Prompt systems · visual QA · failure-mode cataloguing |
| 5 | [Fix log](case-studies/05-fix-log.md): problems I diagnosed and solved | Debugging · root-cause analysis |

## How I work with AI

1. **I own the decisions; AI does the heavy lifting.** I set the goal, the constraints and the engineering choices; AI drafts, codes and calculates.
2. **Two sources when it matters.** A second model, a second simulation, or a datasheet against a listing.
3. **Verify against something real:** checksums after an import, distances against district boundaries, simulations against each other, numbers against field experience.
4. **Flag uncertainty; never guess.** An unclear case is marked and asked about, not filled in.
5. **A human signs off before anything ships.** Nothing goes live without my yes.
6. **Clean by default.** No keys, no client or personal data, nothing from former employers, in anything I publish.

## Tools I use

Claude (models, code, documents, analysis) · Gemini (cross-checks, image generation) · Supabase (database, edge functions) · Python and JavaScript (built with AI) · OpenSCAD · GitHub

## Open to part-time AI work

I'm available for part-time, hourly work, especially where engineering or energy knowledge meets AI:
- **AI training and evaluation** for electrical, energy, solar and HVAC topics: rating and correcting model answers, and writing rubrics;
- **AI workflow building** for operations teams: turning a recurring manual task into a checked, repeatable workflow;
- **Technical content and teaching material** built with AI.

**Contact:** [LinkedIn](https://www.linkedin.com/in/aadarsh-clerk-607060287/) · clerk.aadarsh@elysiantrails.com

## More

- [Follow the Sun](https://github.com/aadarsh-jeevan/follow-the-sun) · [Store Energy Twin (live)](https://aadarsh-jeevan.github.io/store-energy-twin/) · [Elysian Trails](https://elysiantrails.com)

*These write-ups were drafted with Claude and checked by me. The projects' code and data stay private where they're business assets; the method is shared here.*
