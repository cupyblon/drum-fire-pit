# Changelog

What changed between versions of the build guide, and **why**. The newest version is at the top. Commit history has the line-by-line diffs; this file has the reasoning.

Status: **design only. Not yet built or tested.** Performance claims ("hotter, less smoke") are design intent until the test log is filled in.

---

## v2.5: 3D model rotates on all three axes (2026-12-06)

**Changed**
- Rebuilt the 3D model page (index.html / model.html) in real 3D with three.js. It now rotates on all three axes: tilt (X), spin (Y) and roll (Z).
- Controls: three sliders; drag to spin and tilt, Shift+drag (or a two-finger twist on a phone) to roll; scroll or pinch to zoom; Reset, Top view, Side view, Cutaway and Auto-spin buttons.
- The cutaway now ghosts whichever bricks face the viewer, from any angle.
- Risers are drawn in the v2.4 position, under the drum wall.

**Why**
- The old page was a flat drawing that faked depth, so it could only spin around one axis. Being able to tilt and roll it makes the air gap, vents, risers and cap easier to see.

**Trade-off**
- The page loads three.js from a CDN (jsDelivr), so it needs an internet connection. The old version worked offline.

---

## v2.4: Risers under the drum wall, grate and sand upkeep (2026-12-06)

**Changed**
- The 3 riser bricks now point out from the center like spokes, with the outer end about 11 in out, **right under the drum wall**. They used to sit about 6 in from center. Same 3 bricks, same heights. Diagrams and the 3D model are updated to match.
- Bottom grate: run the old grate until it burns out, then swap in a spare grate or plain rebar (6–8 bars, about 1 in apart). No galvanized, painted or epoxy-coated steel.
- Maintenance: refresh the sand every few fires, re-level it each season, and check the bottom grate when raking.
- Test log: added a one-time vent measurement table and a "bottom grate condition" column.
- Parked ideas: a spring review of upgrades based on the test log, budget and use.

**Why**
- Outside reviews (ChatGPT and Grok) flagged that the old grate is now structural. With the risers at 6 in, the drum's weight sat on the grate rim about 5 in past any support, and an old, hot grate can sag and tip the drum. Putting brick under the wall carries that load directly.
- The owner confirmed the old grate needs replacing eventually and has spare grates and rebar on hand, so the guide plans for reuse instead of a purchase.
- Ash mixes into the sand and it drifts, so it needs regular topping up to keep protecting the block (Grok).
- The 80 sq in vent figure is calculated, not measured (Grok). Measuring the real openings once makes the airflow numbers checkable.

**Not changed**
- Vent math. A missing flat brick leaves about an 8¼ × 3¼ in gap, so 80 sq in holds, and the vents are still the smallest opening, so they still control the flow.

---

## v2.3: Local rules, gravel spec, safer quenching (2026-12-06)

**Changed**
- Added a **Local rules (Brookfield, IL)** section. The setback is now **15 ft from buildings**, replacing the old 10 ft. Burning is allowed only between **11 a.m. and 11 p.m.** "Covered" is met by the grate and dome lid.
- The 3 ft × 2 ft size limit is read as applying to the **fire**, not the structure, which is how the International Fire Code defines a recreational fire. The fire is 23 in × 13½ in.
- Recorded the site distances: house about 33 ft, garage over 50 ft, fence over 70 ft.
- Gravel spec: **CA-6** for the pad and clean stone (**CA-7 / #57**) in the block holes.
- New safety rule: aim the water at the ash, **not at hot brick or cast iron**.

**Why**
- An outside engineering review (Gemini) pointed out that Brookfield's 2015 rules are stricter than the guide's old 10 ft setback, and that the size limit was ambiguous. The owner confirmed how the village's rules apply.
- Angular stone with fines tamps into a firm base; round pea gravel rolls. Stone with no fines lets water drain straight through the block holes.
- Cold water on hot brick or cast iron can crack them.

**Not adopted from that review**
- Its infographic had wrong numbers (vents 60 sq in, holes 100 sq in, "9 risers"). The correct figures are 80 sq in, 190 sq in and 3 risers.
- The claim that the sand keeps the block "below 100°C" is unmeasured, so it isn't stated here.

---

## v2.2: Raised on a block platform; seating and cooking (2026-12-06)

**Changed**
- Added a **48 × 48 in platform**: one course of 18 cinder blocks, holes filled with gravel, topped with 1 in of sand.
- Cooking grate is now **28½ in** from the ground, and the rake-out vent sits 8 in higher.
- Added a block-and-slab seat (4 blocks) and a cooking section covering direct heat, two zones, and low-and-slow.

**Why**
- The goals: get the fire off frozen, wet clay; drain water away; make cleanout easier; and cook without bending all the way over.
- The sand protects the block from falling embers. Concrete block cracks when hot coals land on it repeatedly.
- Only one course: two courses (counter height) would put the heat above seated people's heads and use every block on hand.
- A windbreak and a patio were considered and dropped.

---

## v2.1: Open drum on a bottom grate; measured hole area (2026-12-06)

**Changed**
- The drum turned out to be an **open tube with no top or bottom**. The old 23 in grill grate now sits on the risers as the **bottom grate**, and the fire burns on it.
- Measured the drum's holes: ½ × ⅛ in ovals, 16 per 2 × 2 in patch, for **about 190 sq in** open.
- Replaced the rule "vents ≥ hole area" with **"the smaller opening controls the flow."** The vents (80 sq in) are the throttle.
- A new 30 in cooking grate is now a required purchase.

**Why**
- The original design assumed the drum had a solid bottom.
- With the holes measured, the old rule would have called for 7+ vents. Air has to pass through both the vents and the holes, so the smaller of the two sets the flow. Using the vents as the throttle gives simple control: block one with a half brick to calm the fire.

---

## v2.0: Changes from outside reviews (2026-12-06)

**Changed**
- Cap joints are **packed with clay-sand**, checked with an incense smoke test.
- Gravel pad went to 4 in, compacted. One vent doubles as an ash rake-out.
- Added a drum prep checklist, outdoor-only safety, and a test log.
- Grate size is now 30 in (28–32 in works) everywhere, in solid bars ¼ in or thicker, or cast iron.
- Parked ideas: griddle plate, fan.

**Why**
- Grok and ChatGPT reviewed v1.0. The key catch: 19 straight bricks fanned in a circle leave wedge-shaped gaps of about 25 sq in over the air jacket, roughly a third of the intake, so air would escape there instead of going through the drum.
- **Reviewers corrected:** the vent math of 80 sq in is right (bricks laid flat leave a 3¼ in opening, not 3½ in). The cap's weight rests mainly on the ring, so pins aren't needed. The location is Illinois, not Wisconsin.

---

## v1.0: Initial guide (2026-12-05)

- The washer drum inside a 10-sided brick ring with a 2 in air jacket, 3 vents, and a brick cap.
- README, 6 diagrams, and an interactive 3D model.
- Chosen over an earlier, larger idea: a 4 × 7 ft heated stone bench (Korean ondol / Chinese kang style), now parked as a possible spring project.
