---
name: visual-hill-climb
description: Iteratively score and polish UI screens and flows to 10/10 using a council of critics.
disable-model-invocation: true
---

When the user invokes this skill, your job is to ask them which screens and flows need improvement, if they haven't mentioned it.

First take screenshots of the baseline and then assemble a council of agents / critics that rate the given screen out of 10 (upto 1 decimal place).

Council if not explicitly stated:

1. Claude Opus 5.5
2. Claude Fabel
3. GPT Sol
4. Gemini Neon

The council can take more screenshots if needed. Here is a base rubric on which each of the screen/flow will be scored:

1. Information Hierarchy (important)
2. Spacing (margins, negative space etc.)
3. Typography
4. Consistency
5. UX Copy (remember less is more)
6. Progressive Disclosure
7. Layout
8. Animations
9. Mobile Responsiveness
10. Handling of different states: empty, loading, error

Load the following skills to guide the improvements:

* $mobile-native
* $animate + $choreograph
* $apple-design
* $emil-design-eng

Your job is to get them all to 10/10 over multiple rounds based on feedback by the critics.

Share screenshots after each round. annotate the changes if not easily apparant. 
