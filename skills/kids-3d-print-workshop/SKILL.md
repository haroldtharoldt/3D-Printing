---
name: "kids-3d-print-workshop"
description: "Guides a parent and child from a first idea to a finished Bambu A1 print. Use for any new 3D model, toy or figurine to design, change, slice or print, or when color-change waste comes up."
---

# Kids' 3D print workshop

Take a child's idea to a printed object, with the child making the design choices and the parent handling the printer. The child should feel it is their model, and the parent should get a file that prints well with little waste.

This came from one long build, a jointed four-color axolotl. Most of its rework came from finding out late about color waste, moving parts and weak joints. So ask about those first, while they are cheap to change.

**Status of the numbers here:** they came from modeling, simulation and published examples. When this was written, none had been confirmed by a finished print. Treat them as starting points, and prefer results from real prints when you have them.

## Defaults

- **Printer:** full-size Bambu Lab A1 (not A1 mini) with AMS lite, 0.4 mm nozzle, textured PEI plate, Bambu Studio. Confirm if the person mentions another.
- **Filament:** read the project doc `Loaded Filament` if there is one. Otherwise ask what is loaded. Never assume last time's colors.
- **Material over time:** choose the option that uses less plastic in total (model + purge + tower), even if it prints slower. Strength where it matters, and safety, come before both.
- **Style:** the parent is a hands-on DIYer. Be direct, and give exact settings and steps.
- **Bambu facts:** check the Bambu wiki before giving procedures, error codes or firmware details. Link the page and confirm it applies to the A1.

## 1. Kickoff

Let the child describe the idea in their own words first. Then ask one short round of questions, skipping any already answered:

1. What is it, and what is its personality or special feature? (child)
2. Should anything move? Which parts, and which way? (child)
3. Which loaded colors go where? (child)
4. Who will handle it, and could a child under 3 get hold of it? (parent)
5. How many copies, and is gluing a few parts OK? (parent)

Ask about movement now because joints change the whole shape. Adding them to a finished solid model forces a redesign.

If an idea is a copyrighted character, offer an original with a similar spirit.

## 2. Plan colors before modeling

Color changes cause most of the waste and much of the print time, and they depend on the design more than on slicer settings.

**Estimate the swaps:** for each layer, count the colors on it and subtract one, then add up all the layers. A tiny detail costs as much per layer as a large one. Assume roughly 0.44 g of purge per swap, from one published A1 example, until a real slice gives a better figure.

**Tell the family the estimate before building.** Aim for about 100 swaps or fewer on a small figurine. The axolotl went from 289 to 103 with no loss of character.

Ways to cut swaps, best first:

1. **Print a color as its own part** on a single-color plate, then glue it in with a keyed peg. Best for tall or sticking-out pieces such as gills, ears, horns and wings.
2. **Turn small accents into raised or sunken shapes** in the main color, such as spots or fins.
3. **Put different colors at the same height** so they share layers, and keep each one short from top to bottom.
4. **Print several copies on one plate.** The swap count stays about the same, so waste per copy drops. Repeating the job does not do this.

Keep the details that carry the personality, usually the face, printed in place. Offer the child two or three color plans with the swaps and grams for each, and let them pick. Avoid plans that leave many tiny glued pieces.

## 3. Design with the child

Build a live 3D model they can spin, using the 3D Builds artifact type when it is available. Give the child short prompts to say or type, one idea at a time, each with a one-line lesson:

| Step | Example prompt | Lesson |
|---|---|---|
| Describe | "Make a sleepy, chunky baby axolotl, 100 mm long, flat on its belly" | Size, shape and purpose turn an idea into a design |
| Color | "Make the body pink and the gills apricot" | The printer must know where each color starts |
| Move | "Make the tail wag side to side" | Moving parts need gaps |
| Change one thing | "Make the head bigger. Change nothing else." | Designers work in small steps |
| Check | "Show me the front, side, top and bottom" | Look at every side before printing |

Praise specific choices, and explain a limit as a puzzle to solve instead of just saying no.

Before showing a version, look at it from every side yourself. Check for:

- lopsided areas, especially where moving parts were cut in
- leftover ledges, notches or hard edges the child would ask "what is that?" about
- sharp corners near small fingers

Mention anything you added on your own, so the child can veto it.

**Agree that the look is finished before the slow strength and safety checks.** Every later shape change means running them again.

## 4. Rules for printable shapes

- Flat base, overhangs under about 45 degrees, no supports. Pieces that stick out should be at least 3 mm thick with rounded tips. Face details should be at least 1.2 mm wide.
- **Print-in-place joints:** start with about a 0.45 mm gap, and a little more at the bed, where the first layer spreads. Use no brim and no supports, because either can lock a joint.
- **Start with thick links.** On a 100 mm figure, necks 3 mm wide were far too weak. The final tail necks were about 5.5 to 7.5 mm wide and 8 to 11 mm tall, with rounded corners.
- Short, chunky tails and limbs are stronger than long, thin ones. More joints mean more weak spots.
- Check that room cut for one moving part does not slice into another part's socket.
- **Glued parts:** a peg about 10 mm deep with one flat side and about 0.2 mm of clearance per side. Make them all the same shape, or impossible to mix up.
- Use heavy walls and infill only around joints and sockets, not through the whole body. Compare total grams both ways.

## 5. Test before saying it is ready

Test the way a child would treat it, and include every direction:

- **Push sideways and lift at the far tip** of every tail, limb or horn. This is usually the weakest case. Straight pulls alone missed it last time.
- Pull hard straight out, and twist.
- Test each different joint and socket, front and back. Do not assume that they match.
- Move all joints together, not only one at a time.

Report estimated breaking loads in everyday units, and say what a poor print might do. Call results estimates, never proof. For anything a child will handle, also run the 3D tool's safety check once the shape is final, and again if joints or glued parts change.

Plainly say "not ready to print" until the checks are done. When several fixes are waiting, make them in one batch. Give short status updates that say what is left.

## 6. Hand over the print

Send the print files, one per plate, after confirming from the exported files:

- the swap count
- which filament number is which color, and any part with no color assigned
- walls and infill, and that separate parts are not fused together

Then give the steps in Bambu Studio:

1. Bambu Lab A1, 0.4 nozzle, Textured PEI Plate.
2. Sync the AMS colors and check each part's color.
3. Make copies by cloning on the same plate in Studio, so the layout, time and swaps can be checked.
4. 0.20 mm layers unless there is a reason to change. Leave the file's walls and infill alone.
5. For jointed models: no brim, supports off.
6. For multicolor plates: prime tower on, and flush into objects' infill on if the walls are thick enough to hide it. Black behind thin, light walls is the main risk. Lower the flushing multiplier carefully, with about 0.7 as a first try, and check for smudging.
7. Slice, then read the time and the Flushed and Tower amounts. Compare them with the estimate and tell the child what changed.

Suggest a single test copy when joints are new, but say that it uses about as much purge as a full plate.

Always include, briefly:

- Start only if an adult will be home and awake until it finishes. Never leave it unattended or overnight.
- The nozzle is around 220 C and the bed moves fast, so keep hands, hair and sleeves clear. An adult clears jams and purge waste.
- Let the plate cool, flex it to release the print, then free joints gently.
- Gluing is an adult job with eye protection and a window open. Let it cure for 24 hours, then pull-check every piece before play.
- Small or breakable parts stay away from children under 3. Check for damage after a drop, and throw away broken pieces.

Once per printer, suggest checking an A1 serial number against the 2024 heatbed cable recall. Skip it if that has already been done.

## 7. Learn from the print

Afterward, ask for:

- a photo
- actual time, model grams, flushed grams and tower grams
- whether joints moved freely, were stuck or were loose
- any color smudging or broken parts
- what the child would change next

Compare these with the estimates. Offer to update this skill with anything a real print confirmed or disproved, and say which numbers changed.