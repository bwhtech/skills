---
name: tactile-taste
description: Build web animation that feels like a real material, in the style the user picks. Pass a taste such as paper, solid, liquid, glass, clay or cloth, a mix of two, or any words of your own ("wet cement", "calm", "arcade"), and every movement, surface, press and sound follows it. Use when asked to animate a page, build an interactive intro or product reveal, make a UI feel physical, or restyle motion to a named material or mood.
argument-hint: "[taste] [quiet|bold] [what to build or animate]"
---

# Tactile Taste

Motion feels generic when everything moves the same way: fade in, slide up, done. Real things don't. Paper folds, stone stops dead, water stretches and lets go. This skill picks **one material** and lets it decide how everything on the page moves, looks, reacts and sounds.

## 1. Settle the taste

**The user already named one** ("/tactile-taste paper", "make it feel liquid", "solid but quiet"): use it and skip the picker.

**There is a `taste.md` in the project root:** use it, and say so in one line so they can change it.

**Otherwise, show the picker before doing anything else.** Do not choose for them and do not start building. Ask one question, "What should it feel like?", with these choices:

| Choice | What to say about it |
| --- | --- |
| Paper | Folds, slides and settles. Light and dry. |
| Solid | Heavy blocks that slide, hit and stop dead. |
| Liquid | Buds, stretches, joins and lets go. |
| Glass | Clear panes gliding over what is behind them. |
| Describe your own | Any words: clay, cloth, wet cement, calm, arcade. |

- Put the one that suits this job best first and mark it as recommended. On an existing site, judge by its colours, corners, shadows and type.
- End each line with a few words on what it would do **here**, such as "the menu unfolds from its button".
- Use the question tool if there is one, so they can click. If that tool adds its own free text choice, let that be "Describe your own" and mention it in the question instead of listing it twice. Without such a tool, send a short numbered list and wait for the reply.
- If they pick "Describe your own" without describing anything, ask for a few words. Whatever they write is enough to start; do not follow up with more questions.
- If nobody can answer, take the recommended one and say so in the final report.

Then read the matching card in [reference/tastes.md](reference/tastes.md). A word with no card is not a problem: that file ends with how to write one. Never refuse a taste, and never quietly swap it for one that has a card.

**Two tastes** ("paper and liquid"): the first decides how things move, the second only colours the surface. Two materials both moving looks like two websites.

**Strength:** `quiet` halves distances and overshoot and drops ambient movement. `bold` allows one big signature moment per view, not bigger everything. Default sits between.

Before building, tell the user in two or three lines what the taste will mean here: what the main thing does when it arrives, when it is touched and when it leaves. Then carry on without waiting for a reply. If they want to keep it, write those lines and the chosen values to `taste.md`, so the next run matches.

## 2. Pick the job

- **Stage:** a standalone piece, such as an intro, a reveal or a story. The material sets everything, including palette, type, objects and background. An intro or reveal plays by itself once, then stays there to be played with. Something the user opens, such as a menu or a panel, waits for them.
- **Polish:** an existing site. Layout, colours, type and content stay exactly as they are. The material shows only in how things move, press and settle. If the change would show up in a still screenshot at rest, it does not belong here. Shapes that appear during a move and are gone after it are fine. If the site already shows what is selected or done, keep that look and animate only the change into it. Add sound only if the user asks for it, since its switch would be a visible change.

If it isn't clear which one is wanted, assume polish for an existing project and stage for an empty one.

## 3. Rules every taste obeys

**Things come from somewhere.** Everything enters from the control that called it, an edge, a hinge, or another object, and goes back the same way. The material decides how: paper unfolds from it, liquid buds off it, solid slides out from behind it.

**Same matter, new shape.** When one view becomes another, carry the pieces across and rearrange them. Remove and re-add only what has no counterpart.

**The material sets the physics.** Use springs with the card's response and damping, not a duration picked by feel. Things that fall or are thrown speed up until they hit something, and the spring only takes over after contact. Either way, start from the current position and speed, so grabbing or reversing something halfway never jumps.

**Leaving is quicker than arriving.** About a third quicker, with no delay before it starts. Put stagger delays on the entering state only, or replays leave ghosts behind.

**Weight is consistent.** Big things start slower and travel less. Small things react first. Two objects of the same size and material never move at different speeds without a reason you can say aloud.

**Order comes from cause.** The thing touched moves first, its neighbours answer, the rest follow by distance. A container arrives before what it holds. Each next piece is released by something you can see: a landing, a gap opening, a pull reaching it. An equal delay down a list is the generic look this skill exists to avoid.

**A change of state is an event too.** Done, selected, on and off are shown by something happening to the material, as in the card's Marked line, along with a sign that works without colour or motion.

**One world.** One light direction, one kind of edge, one way of drawing. No stock emoji, photo cutouts and flat icons in the same scene unless the material explains it, such as photos printed on paper.

**Words stay readable.** Text may ride on a surface that moves, but its letters are never stretched, melted or blurred while someone could be reading them. Turning with a page or a flap is fine.

**Stillness is part of it.** One thing asks for attention at a time. At rest, at most one slow ambient movement, and none in polish jobs.

**Sound is optional and off at first.** Make it in code from the card's Sound line, start muted, give it a visible switch and remember the choice. Browsers keep a page silent until a click or key, so never plan an opening that depends on being heard.

**Everyone can use it.** With reduced motion on, an intro opens already finished, and a menu or panel stays closed until used, then switches at once. Everything works by keyboard, focus is visible, and no information lives only in motion or sound.

## 4. Build

1. Write the beats first: what happens, in what order, what causes each one. Five beats beat fifteen.
2. Find the **signature move**, the one thing only this material could do here. Spend most of the effort on it. If the same animation would suit another taste unchanged, it is not a signature yet.
3. Use the lightest tool that can do it honestly: CSS transforms first, then SVG or canvas for bending outlines, then WebGL for real deformation. Do not fake a bend or a melt with scale and fade.
4. Animate transform and opacity wherever that is enough. When an outline has to bend, redraw one small shape per frame, never the page around it. Moving layout, large blurs and big shadows every frame will stutter; swap or crossfade prepared versions instead.
5. Clean up. Stop loops when off screen or when the page changes, and never attach the same listener twice.

## 5. Check with your eyes

Do not call it done from the code alone. In a real browser:

- Capture stills at rest, **halfway through** the signature move, settled, pressed, and just after a replay. Halfway means the moment the material shows most, such as the fold standing up or the neck at its thinnest, not half of the time. Pause or step the page's clock to catch it exactly, rather than guessing a delay. Then at phone width, and with reduced motion on. Open every image and look at it.
- **Material test:** hide the taste's name and look at the halfway still. Would a stranger name the material, or something close? If not, the signature move is too timid or too generic. Fix that before polishing anything else. For moves too small for a still, such as a nudge, compare two frames.
- Hunt for overlapping text, clipped edges, pieces that vanish instead of leaving, shadows that disagree about the light, and anything still moving after it should have settled.
- Spam the control and reverse it halfway. Nothing jumps, sticks or doubles.
- Record the gap between animation frames for about five seconds while using it. The middle value and the slowest 5% stay near 16.7 ms at 60 Hz. The console is clean, and the loop stops once everything has settled.

Report what was checked and what was not, such as a real phone or how the sounds feel by ear.

## Never

- The same fade and rise on every block.
- Bounce on everything. Overshoot belongs to materials that have it.
- Effects that belong to a different taste because they look impressive.
- Endless wobble, drift or glow with no cause.
- Redesigning a site when asked to animate it.
