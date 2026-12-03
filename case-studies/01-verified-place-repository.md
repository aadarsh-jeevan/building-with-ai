# 1. A verified travel-place database, built with two AI models and a human in the loop

**Result:** 3,400+ places, each with a checked location, district, category and crowd level. Goa, Karnataka and Kerala (about 2,500 places) power the DIY itinerary generator on [elysiantrails.com](https://elysiantrails.com); Gujarat (896 places) is imported and launching soon.

**Skills shown:** AI output evaluation · cross-model adjudication · data validation · SQL · human-in-the-loop review · writing review guidelines

## The problem

A travel planner is only as good as its places. Saved map lists are messy: wrong pins, duplicates, vague names, places that aren't travel spots at all. And "how crowded is it?" has no clean source. Getting it wrong sends a group of 80 students to the wrong town, or to a "quiet" spot that's packed.

## What I directed AI to build

A repeatable pipeline that turns one exported list into verified records. For Gujarat (943 exported places):

1. **Locate:** decode coordinates from each map link, then assign the district from a boundary map, with hand fixes for enclaves and border pins.
2. **Clean:** apply category rules with hand overrides, remove non-travel spots, and merge duplicates.
3. **Rate crowds twice:** Claude rated every place, and Gemini rated it again independently.
4. **Adjudicate:** the two models agreed on 523 of 926 places and differed on 403. Instead of averaging, I wrote resolution rules. For example: city gates stay Offbeat, because traffic isn't visitors; monsoon-only crowd-pullers cap at Moderate; fixed circuit stops take the stricter rating; permit-limited sites keep the original call.
5. **Review:** a 16-column sheet with both models' calls, the agreement flag and a suggested final value. I approved every change before import.
6. **Import and prove it:** insert in batches, then check the row count and a field-by-field checksum against the approved file.

Waterfalls get an extra pass: whether the flow is perennial, seasonal or ephemeral.

## How I checked it

- A checksum match between the database and the approved file, not "it looks right".
- An audit query flagging any place more than 90 km from its district's median position. It caught about 15 pins that pointed to a same-name place in another state.
- Where the two models disagree, a rule decides, and the rule is written down so the next state is rated the same way.
- Uncertain cases are flagged, never guessed.

## What went wrong, and the fix

- **A database trigger silently undid manual fixes:** it re-decoded coordinates from each link on insert, sending one corrected park back to the wrong continent. Fix: set corrected coordinates with a separate update after the insert. Lesson: verify after every write, not just once.
- **A duplicate kept the wrong pin.** Of two rows for the same beach, the one kept was about 8 km off. Fix: compare the pins of duplicates before deleting either.
- More in the [fix log](05-fix-log.md).

## Why it matters for AI work

This is the core of AI evaluation work: two model outputs, a disagreement rate, explicit rubrics to resolve them, and a human sign-off before anything ships.
