# 4. Keeping 17 characters consistent across AI-generated comics

**Result:** a comic universe with 17 locked characters and two robots, kept visually consistent across episodes, frames and group posters, all made with AI image generation. Published as *Elysian Verse*.

**Skills shown:** prompt systems · visual QA · failure-mode cataloguing · version control of creative assets · content-safety rules

## The problem

AI image models drift. A character's face changes between frames, a watch jumps wrists, glasses swap between two similar men, and a bindi or the lettering on a T-shirt disappears in group shots. With one character that's annoying; with 17 across dozens of frames, the story stops making sense.

## The method

1. **A written lock per character** before any image: height, hair, eyes, outfit and accessories, which wrist the watch is on.
2. **Anchors that belong to one character only.** For example, only one character wears a smartwatch, and only one has light eyes. An anchor matrix makes clashes visible at a glance.
3. **A fixed house-style prompt prefix,** then a design sheet per character: 4 full-body views and 3 face close-ups on one canvas.
4. **One chat per character; one fix per message; edit rather than regenerate.** Regenerating loses what was already right.
5. **Side-by-side checks** for pairs: heights, anchors and a pose from the story.
6. **Group shots:** no more than 10 reference images, locked sheets only, and never contradictory staging.

## The failure-mode catalogue

The most useful artefact is the list of what the model reliably gets wrong:
- moves watches to the wrong wrist, and turns analogue watches into smartwatches;
- drifts glasses shapes, and swaps glasses between similar-looking characters;
- drops small anchors (bindis, nose studs, T-shirt lettering) in group scenes;
- renders some colours too close to skin tone in crowds;
- reads contradictory staging literally, which breaks the pose.

Each has a standard check before a sheet is locked, and a one-line fix.

## Rules for anything published

No real brands, logos or famous characters; real people only with consent; sensitive themes handled with care and a helpline; and the creator's approval on every post.

## Why it matters for AI work

Consistency at scale is the same problem companies face keeping AI output on-brand across many people and documents: written specs, anchors, a catalogue of known failures, and QA before release.
