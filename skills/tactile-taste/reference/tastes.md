# Taste cards

Each card answers the same questions, so any two can be compared and a new one can be written the same way.

**Spring** is response in seconds, then damping. Response is roughly how long it takes to get there. Damping 1 stops with no overshoot, and lower numbers swing past and come back. These are starting points for a medium object, about the size of a card: go slower for bigger ones, quicker for smaller.

**Marked** is what happens when something is done, selected or switched on. **How** is a plain hint for building the signature move, not the only way.

| Taste | Spring | When pushed | Never |
| --- | --- | --- | --- |
| paper | 0.45, 0.88 | bends and folds | stretches |
| solid | 0.35, 1.0 | shoves its neighbour | bends or fades |
| liquid | 0.70, 0.65 | bulges, splits, joins | has a corner |
| glass | 0.50, 1.0 | slides flat | bounces |
| clay | 0.50, 0.75 | dents, slowly recovers | snaps |
| cloth | 0.80, 0.70 | drapes, trails behind | moves all at once |

---

## Paper

Light, thin, dry. It can bend and crease but **its size never changes**.

- **Look:** one warm or coloured stock, one or two ink colours, crisp cut edges, faint grain. The shadow is small and close, and widens as a sheet lifts. Stacks show their lower edges.
- **Arrives:** unfolds along a crease, slides out from under another sheet, or drops with a slight tilt and settles.
- **Changes:** turns over, folds into its next shape, or a sheet is laid on top.
- **Leaves:** folds shut or slides back under. Save tearing and crumpling for deleting something.
- **Touched:** the nearest corner lifts on hover. Pressing flattens it and its shadow shrinks.
- **Together:** dealt from a pile, one sheet at a time, each resting at its own small angle, 2 degrees at most and the same every time.
- **Sound:** a short dry rustle, with a soft tap as it lands.
- **Marked:** a pen stroke, a stamp, a punched hole or a folded corner.
- **Signature:** a real fold. The two halves turn about the crease and the turning half darkens as it faces away from the light.
- **How:** nest each flap inside the one it hangs from, so turning one carries the rest. Share one gentle perspective. Give the back its own blank face, a shade darker than the front with the same grain, or it reads as a grey slab. The front only shows once the flap has passed upright.
- **Goes wrong when:** sheets scale up from nothing, or a beige background is doing all the work.

## Solid

Wood, stone, metal. Heavy, exact, **perfectly rigid**.

- **Look:** name the actual material first, such as oak, slate, brass or painted steel, and take the colours from it. Two materials at most, one for the frame and one for the parts. Visible thickness on one side, a tight shadow where it touches, one hard light, small consistent bevels.
- **Arrives:** slides in along a rail, swings on a hinge, or falls and stops. It starts slowly, because it is heavy, speeds up, and stops at once on contact. Do not let it ease gently into place.
- **Changes:** turns to show another face, or slots into a new place with a click.
- **Leaves:** along the same rail, or pushed out by whatever replaces it.
- **Touched:** goes down 2 to 4 px and bottoms out. Dragging is one to one, and it glides a little after release, then friction stops it.
- **Together:** by contact. The first block hits the second, which moves because it was hit. For pieces arriving in turn, the landing of one releases the next.
- **Marked:** pushed in and staying in, a peg dropped in its hole, or a switch thrown.
- **Sound:** a low knock with a tiny click on top. Bigger is lower.
- **Signature:** an impact with a consequence. Something lands, and what was already there shifts a pixel or two.
- **How:** speed up under gravity until the edges meet, stop in that same frame, and hand a small share of the speed to whatever was hit. Play the knock on that frame too.
- **Goes wrong when:** anything fades, squashes or bounces like rubber.

## Liquid

Water, oil, mercury. It has no shape of its own, but **the amount never jumps**: wider means shorter, and it only grows while something is visibly feeding it.

- **Look:** smooth closed outlines with no corners, a thin bright line where the edge catches light, colour deeper where it is thicker.
- **Arrives:** buds from its source. A neck stretches, thins and lets go, and the drop rounds itself off. Or a level rises, with its surface tilting and settling.
- **Changes:** two pools touch, a bridge forms, and they pull into one. Splitting is the same thing backwards.
- **Leaves:** is drawn back into its source or drains away, narrowing as it goes.
- **Touched:** the surface swells toward the pointer. A press sends one ripple out from the exact point.
- **Together:** a single stream along one path, each drop following the one ahead.
- **Sound:** a round blip that falls in pitch, lower for bigger drops.
- **Marked:** it fills up, changes colour from the point of touch outward, or a drop joins it.
- **Signature:** the neck. Hold the stretch about 80 to 120 ms longer than feels safe, then let it snap and recoil at both ends.
- **How:** draw the source and the drop as one outline that blends smoothly where they come close, on canvas or in a shader. Keep words on a separate layer above, so only the shape melts. When a small drop must become a big panel, let the source keep pouring until it is full.
- **Goes wrong when:** the text melts too, it wobbles forever, or the whole idea is a gradient blob.

## Glass

Thin, clear, stiff. Its beauty is in **what is behind it**.

- **Look:** a softened view of what sits behind, a hairline bright top edge, a faint shift at the rim. It needs something worth seeing underneath. Keep text contrast at 4.5 to 1 or better.
- **Arrives:** slides in flat, parallel to the other panes, or turns from edge on to face on.
- **Changes:** panes slide across one another, or one parts along a clean straight line.
- **Leaves:** slides out, or turns edge on until it is only a line.
- **Touched:** a highlight glides along the edge, following the pointer. The pane moves toward its background a little when pressed.
- **Together:** by depth, nearest first, and further panes travel less.
- **Sound:** one quiet, clear, high note with a short tail.
- **Marked:** it lights along its edge, or clears from frosted to transparent.
- **Signature:** a pane crossing something bright or detailed, with the view through it changing as it goes.
- **How:** move the pane and keep the background still, with one blur layer only. Shift the picture slightly at the rim to suggest thickness.
- **Goes wrong when:** there is nothing behind it, blurs are stacked three deep, or grey text sits on fog.

## Clay

Soft, dense, handmade. It takes a shape and **remembers being touched**.

- **Look:** chunky rounded forms, matte, broad gentle shading, slightly uneven edges. A few warm colours, each object a single one.
- **Arrives:** a small lump swells into its shape, or it lands, flattens a little and slowly rises again.
- **Changes:** is squeezed from one form into the next, passing through a plain lump.
- **Leaves:** is pressed flat, or rolled into a ball and flicked away.
- **Touched:** a dent forms under the finger and fills back over about 400 ms.
- **Together:** they crowd up and squash slightly where they meet.
- **Sound:** a low soft thud with no ring.
- **Marked:** a thumbprint that stays, or a small piece of another colour pressed on.
- **Signature:** the dent. It appears exactly where the press was and recovers slower than the finger leaves.
- **How:** push the outline and the shading in together around the touch point, and bulge the nearby edge out a little, because the clay has to go somewhere.
- **Goes wrong when:** it snaps back like rubber, or shines like plastic.

## Cloth

Silk, linen, a flag. Light and floppy, **always held somewhere**.

- **Look:** long soft folds shown with shading rather than outlines, and a hem or an edge that hangs. One fabric, one colour.
- **Arrives:** drops from a held edge and unrolls, or is pulled in by one corner with the rest trailing.
- **Changes:** a wave runs across it, and the new side shows behind the wave.
- **Leaves:** is pulled away from one corner, narrowing as it is gathered.
- **Touched:** hovering makes a slow swell. Dragging pulls the point under the finger, and the rest follows late.
- **Together:** hung in a row, a passing movement stirs each in turn.
- **Sound:** a soft breath of air, with a light flap at the end.
- **Marked:** pinned up, tied, or turned to show the other side.
- **Signature:** the lag. The held point leads, the far edge arrives last and swings once.
- **How:** split the sheet into a grid and make each part follow the one nearer the held point, slightly late. Shade each part by which way it leans.
- **Goes wrong when:** the whole sheet moves as one piece, or it ripples forever with no wind.

---

## Writing a new card

For any word without a card, answer these. Two minutes here saves an hour of tuning.

1. **What is it made of?** Turn moods and eras into matter first. "Calm" could be still water or heavy linen. "Arcade" could be chunky plastic buttons and stepped light. "Brutalist" could be raw concrete slabs. Say which you chose, in one line, so the user can correct it.
2. **What can never happen to it?** This rule does more than any other. Paper never stretches. Solid never bends.
3. **How heavy is it, and how does it stop?** That gives the spring. Heavy means a slow start. Dead stop means damping 1. Springy means 0.6 to 0.75.
4. **What does it do when pushed?** Bend, dent, slide, split, ring, shatter, or nothing.
5. **How does its edge catch the light?** That gives the outline, shadow and highlight.
6. **What does it sound like when it lands?** Pitch from its size, length from how much it rings.
7. **How does it show that something is done or chosen?** That is the Marked line.
8. **What can only this do?** That is the signature move.

Then fill in the same lines as the cards above. If two answers would fit another card just as well, keep going until they don't.

**Worked example, "wet cement":** thick, grey, slow. Never springs back. Spring 0.9, damping 1. Pushed, it takes a print and keeps it. Edge is dull with a damp sheen. Lands with a low slap. Marked: a print pressed in. Signature: a press leaves a mark that stays for the whole visit.
