# Worked example: a visual-proof video (Visual Intuition archetype, M0-M1)

## User request

> I want to start a maths channel in the 3Blue1Brown spirit. First video: why a^2 + b^2 = c^2 is true, for people who hated maths at school. About 8 minutes, plus a Short.

## Skill response (abridged)

**Questions asked once:** voice (own or ElevenLabs)? Manim installed? Any palette preference? Assumed: ElevenLabs v3 with direction, Manim available, default palette.

**Central question (puzzle form):** "Three squares sit on the sides of a right triangle. Why do the two small ones always exactly cover the big one, for every right triangle?"

**Research ledger excerpt**

| Claim | Evidence | Source | Checked by | Status |
| --- | --- | --- | --- | --- |
| Rearrangement proof is valid for all right triangles | Area of big square computed two ways | Standard geometry textbook (record edition + page) | Worked by hand; symbolic check in SymPy | confirmed |
| The converse also holds | Euclid, Elements I.48 | a published translation (record edition) | Textbook | confirmed |
| Babylonian tablet Plimpton 322 lists Pythagorean triples | Scholarly article on the tablet | record the source | `source-verification` | wording: "lists number pairs that generate such triples", avoid stronger claims |
| "Pythagoras proved it first" | Disputed | MacTutor + scholarly history | `source-verification` | do NOT claim; say "named after Pythagoras, known earlier" |

**Outline (five movements, 8:00)**

| Beat | Movement | Time | Picture | Equation allowed |
| --- | --- | --- | --- | --- |
| [B01] | Puzzle | 0:00-0:50 | Three paper-like squares on a triangle; small ones poured as sand into big one | none |
| [B02] | Puzzle | 0:50-1:20 | Try a different triangle; still fits; "is this luck?" pause card 3 s | none |
| [B03] | Intuition | 1:20-3:40 | Big square of side a+b with four triangles; rearrange; uncovered area is c^2 then a^2 + b^2 | none, colours only |
| [B04] | Formalism | 3:40-5:10 | Colours turn into symbols: blue a^2, yellow b^2, red c^2 | (a+b)^2 = c^2 + 4(ab/2) |
| [B05] | Generalisation | 5:10-6:40 | Make the angle 100 degrees: it fails; law of cosines term appears as the error | c^2 = a^2 + b^2 - 2ab cos C (labelled IDEA, briefly) |
| [B06] | Generalisation | 6:40-7:20 | 3D: diagonal of a box, applied twice | d^2 = a^2 + b^2 + h^2 |
| [B07] | Wonder | 7:20-8:00 | Distance in n dimensions; tablet silhouette; credit "known long before Pythagoras" | none |

**Style routing:** `3blue1brown-style` through `manim-animation-engine` for B03-B06; B07 tablet as a labelled illustration via `ted-ed-paper-cutout-style` (no photo unless a licensed museum image is found and credited).

**Representative sample for the style gate:** B03 rearrangement, 15 s, 16:9 and 9:16.

**Short (45 s):** 0-3 s "These two squares always fill this one."; 3-35 s rearrangement; 35-45 s statement with colour-matched equation; last frame loops to the first.
