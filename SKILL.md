---
name: math-channel-playbook
description: "Niche playbook for mathematics YouTube channels, Shorts and courses: positioning, audience levels, content pillars, evergreen and timely topic ideas, research sources (arXiv math, MathWorld, OEIS, Quanta, MacTutor, textbooks), an intuition-first script structure (concrete puzzle → intuition → formalism → generalisation → wonder), proof and notation accuracy rules, and routing to the right animation styles (3Blue1Brown-style, Manim, whiteboard, data motion, 3D). Use when the user says \"math channel\", \"maths video\", \"explain a theorem\", \"visual proof\", \"like 3Blue1Brown\", \"Numberphile-style topic\", \"math Short\", \"math course\", \"mathematical cinematics\" or wants a series plan for mathematics. It composes sibling skills; it does not draw scenes itself."
---

# Mathematics Channel Playbook

A niche system for making mathematics feel inevitable and beautiful without lying. It plans the channel and series, sets the research standard for mathematical claims, gives the intuition-first script shape, and routes each beat to the sibling style and engine that animates it best.

## When to use

- Planning a maths channel, playlist, course or Shorts line.
- Producing a single maths video: a theorem, a proof, a puzzle, a concept (eigenvectors, primes, infinity), a history-of-maths story.
- Deciding how to visualise a mathematical idea and which engine to use.

## When not to use

- You already know the visual and need the scene built: go straight to `3blue1brown-style` or `manim-animation-engine`.
- Statistics stories driven by real-world data: `visual-capitalist-data-style` (use this playbook only for the maths inside).
- Machine-learning architecture explainers: `computer-vision-education-playbook` or `neural-network-explainer-style`.
- Physics or engineering mechanisms: `ultimate-explainer-playbook` with `branch-education-cutaway-style`.

## Inputs

Ask once, batched:

1. Goal: channel plan, series plan, or one video (topic or "find me one").
2. Audience level (see ladder) and the maths the viewer is assumed to know.
3. Format: long (10-25 min), mid (5-9 min), Short (30-60 s), course lesson.
4. Preferred look if any ("3Blue1Brown-style", chalkboard, playful) and engine (Manim, Canvas, both).
5. Voice: own voice or ElevenLabs with direction (house policy). Aspect(s).

## Workflow

1. **Position** (channel plans). Choose archetype, ladder and pillars below; hand cadence and identity to `channel-niche-strategy`. Gate: positioning approved.
2. **Series.** Fill `templates/series-plan.md`, drawing on `references/topic-bank.md`. Gate: series list approved.
3. **Topic and hook.** For a single video, state the central question as a puzzle a 14-year-old could ask. Score with `topic-discovery`. Gate: topic approved.
4. **Research.** Use the source table; prove or check every claim yourself or cite a proof. Record in `research/ledger.md` with a "checked by" column (worked by hand, computed with SymPy, cited textbook theorem number, formal library). Hand off to `source-verification` for history and attribution claims. Gate: research direction approved.
5. **Outline.** Use the five-movement structure below with `story-architecture`. Mark for each beat: the picture, the one equation allowed, and the misconception it defuses. Gate: outline approved.
6. **Script.** `retention-scriptwriting` writes narration; keep every symbol spoken the way it is drawn. Gate: script approved.
7. **Voice sample.** `voiceover-direction`; maths needs slower delivery (130-150 wpm) and a pronunciation list for names and symbols. Gate: voice sample approved.
8. **Style + sample.** Route beats with the table below. Produce one 10-20 s representative animation (usually the key insight beat). Gate: style + sample approved.
9. **Shots and build.** `storyboard-shot-planning` -> scenes in `manim-animation-engine` or `deterministic-canvas-engine`. Gate: first full scene approved.
10. **Finish.** `sound-design-mix`, `video-assembly-render`, `video-quality-review` (plus the checklist here), `youtube-publishing-kit` with a sources and errata section in the description.

## Method

### Channel positioning

| Archetype | Promise | Signature |
| --- | --- | --- |
| The Visual Intuition channel | "See why it is true" | Long-form, animated proofs, dark canvas, calm narration |
| The Puzzle Box | "A puzzle you cannot stop thinking about" | Mid-length, open with a challenge, pause-and-try moments, solution reveal |
| The Maths Storyteller | "The people and the drama behind the ideas" | Documentary pacing, archival portraits, the idea rebuilt on screen |

### Audience ladder

- M0 Curious: arithmetic, fractions, a little geometry. No algebraic notation in the first 2 minutes.
- M1 High school: algebra, functions, basic trigonometry, sequences.
- M2 Early university: calculus, linear algebra, proofs by induction and contradiction.
- M3 Maths students: analysis, abstract algebra, topology, probability theory.
- M4 Research-adjacent: recent results, explained with honest simplifications.
State the level in the first 30 seconds ("you only need ___").

### Content pillars

1. Visual proofs. 2. Puzzles and games. 3. Big ideas (infinity, symmetry, randomness, dimension). 4. Tools that power the world (Fourier, linear algebra, graphs, cryptography). 5. History and people. 6. New results explained (timely).

### Evergreen series ideas

1. Why the sum of the first n odd numbers is a square (dissection proof, M0).
2. Countable vs uncountable infinity: the diagonal argument (M1-M2).
3. Eigenvectors as directions a transformation does not turn (M2).
4. The Fourier series as a sum of rotating circles (M1-M2).
5. Why there are exactly five Platonic solids (M1, Euler characteristic).
6. The Monty Hall problem, simulated 10,000 times on screen (M0).
7. The birthday paradox and hash collisions (M1).
8. Euler's formula from rotation, not from series (M2).
9. Graph colouring: maps, schedules and the four colour theorem's computer proof (M1).
10. The prime number theorem as a counting race (M2).
11. Möbius strips, orientability and why a sphere cannot be combed flat (M1-M2).
12. Public-key cryptography from modular arithmetic (M1).
13. The central limit theorem with falling balls (M1).
14. Fixed points: why a crumpled map always has a point over itself (M1).

More, with levels and visual hooks: `references/topic-bank.md`.

### Finding timely topics

1. Watch Quanta Magazine's maths section, arXiv listings (math.CO, math.NT, math.GT and others), major prize announcements (Fields, Abel, Breakthrough) and notable formalisation news.
2. For each candidate, ask: can the statement be shown to M1 viewers in one picture? Is there a verified preprint or published paper? Has an expert commented publicly?
3. Never present an unrefereed preprint as settled; say "a preprint claims" and date it. Revisit after refereeing.
4. Anniversaries and calendar hooks (Pi Day, a mathematician's birth centenary) work only if the content stands alone.

### Research sources

| Source | Good for | Caution |
| --- | --- | --- |
| arXiv (math.*) | New results, original statements | Unrefereed; check versions and comments |
| Published papers / journals, zbMATH Open, MathSciNet | Refereed statements, citation trails | Paywalls; cite the published version |
| Textbooks (standard undergraduate texts in the area) | Precise definitions, proofs, theorem numbers | Notation differs between books; pick one and say so |
| Wolfram MathWorld | Definitions, formulas, references | Verify edge cases; secondary source |
| OEIS | Integer sequences, first terms, references | Check the A-number and its references |
| MacTutor History of Mathematics | Biographies and history | Popular history myths still need a primary source |
| Quanta Magazine | Accessible framing of recent research, expert quotes | Journalism, not proof; cite the underlying paper |
| nLab, Stacks Project, Lean mathlib docs | Advanced definitions, formal statements | Very technical |
| MathOverflow / Math StackExchange | Leads, counterexamples, references | Not authoritative on their own |
| SymPy, SageMath, Desmos, GeoGebra | Checking computations and pictures | Show numeric checks as checks, not proofs |

Depth and checking procedures: `references/topic-bank.md` (sources section).

### Script structure: puzzle -> intuition -> formalism -> generalisation -> wonder

| Movement | Share of runtime | Rules |
| --- | --- | --- |
| 1. Concrete puzzle | 8-12 % | A specific case with numbers or a picture. Invite a pause ("try it"). No symbols yet. |
| 2. Intuition | 30-35 % | Build the key picture step by step; one moving object per idea; name things only after they are seen. |
| 3. Formalism | 20-25 % | Translate the picture into notation, colour-matched to the picture. Show the precise statement and conditions. |
| 4. Generalisation | 15-20 % | Vary a parameter, break a condition, show where it fails (counterexample). |
| 5. Wonder | 8-12 % | Connect to something unexpected; an open question; credit the people. End on a picture, not a summary slide. |

Pacing: one new symbol per 20-30 s at most. After each new equation, hold 2.5-4 s without narration or with a restatement. Shorts compress to puzzle (0-3 s) -> picture (3-40 s) -> statement (40-55 s) -> loop-back.

### Openers, acts and pacing in this niche

Every film follows docs/ART-DIRECTION.md: the idea is on screen within 3.5 s (never a title card or greeting first), 4-6 acts each with its own camera position and light, a one-sentence visual brief per beat ("The viewer sees [object] do [action] in [place], revealing [idea]"), one main phrase or number per beat, a focus change every 3.5-5 s (Shorts 1-2 s), and burned-in captions in their own band (16:9 y 860-988; 9:16 y 1500-1700). Equations count as the beat's main phrase: one new equation per beat.

| Opener | Maths example (hypothetical) | Build in |
| --- | --- | --- |
| Paradox | Two dissections of the same square that seem to give different areas | `3blue1brown-style` |
| Challenge (scale shock) | Fold a sheet of paper 42 times; the stack grows past the Moon | `scale-comparison-3d-style` or `3blue1brown-style` |
| Divergence | Two sequences that agree for the first 5 terms, then split hard | `3blue1brown-style` |

- The five movements are the acts (puzzle, intuition, formalism, generalisation, wonder), plus an out that returns to the puzzle picture.
- The 2.5-4 s hold after a new equation is a planned hold: keep a slow highlight or colour-match pulse running so it is not a frozen frame.

### Style routing

| Video type | Primary style/engine | Combine with |
| --- | --- | --- |
| Visual proof, linear algebra, calculus, transformations | `3blue1brown-style` via `manim-animation-engine` | `kinetic-typography-style` for Short cut-downs |
| Puzzle / game / probability simulation | `deterministic-canvas-engine` with seeded simulations | `3blue1brown-style` for the formal step |
| Chalkboard derivation, M0-M1 tone | `whiteboard-sketch-style` | `stickman-minimal-style` for a recurring "student" figure |
| Statistics with real datasets | `visual-capitalist-data-style` | `3blue1brown-style` for the theorem |
| 3D geometry, polyhedra, surfaces, topology | `3blue1brown-style` (3D scenes) | `scale-comparison-3d-style` for size-of-numbers stories |
| Algorithms and graphs | `3blue1brown-style` | `bytebytego-system-design-style` for applied systems (e.g. routing) |
| History of mathematics | `ted-ed-paper-cutout-style` or `lemmino-noir-style` | `cinematic-documentary-playbook` for archival rules |
| Big numbers and growth | `scale-comparison-3d-style` | `kinetic-typography-style` |

Keep one primary look per series. Default palette if the user has none: background `#14161C`, primary blue `#5DA9E9`, accent yellow `#F2C14E`, contrast red `#E2635B`, green `#6CC08B`, text `#ECE8E1`; serif or LaTeX for equations at >= 44 px in 16:9 and >= 52 px in 9:16.

### Accuracy rules

1. State hypotheses. "Every continuous function on [a,b] attains a maximum" not "every function has a maximum".
2. Distinguish proof, heuristic, numerical evidence and conjecture on screen (small label: PROOF / IDEA / EVIDENCE / OPEN).
3. A picture proof must be checked for the general case; if it only shows n = 5, say so.
4. Notation consistent with one named convention; define every symbol on first use.
5. Attribution: name who proved what only with a source; flag disputed priority ("usually credited to").
6. Simplifications are announced ("we are ignoring the case where ..."). Errata go in a pinned comment and the description.
7. Never fabricate quotes from mathematicians or invent historical anecdotes.

## Quality checklist

- [ ] Idea on screen within 3.5 s with one of the openers above; 4-6 acts with their own camera and light; every beat has a visual brief and passes the two-second no-text test; captions clear of focal objects.
- [ ] Central question is a concrete puzzle, stated in the first 15 s.
- [ ] Every theorem on screen has its conditions and a ledger source or a checked proof.
- [ ] Each equation is colour-linked to the picture it describes.
- [ ] No more than one new symbol per 20 s; each equation held >= 2.5 s.
- [ ] Counterexample or boundary case shown in the generalisation movement.
- [ ] Proof/idea/evidence/open labels are correct.
- [ ] Narration pronounces symbols as drawn; pronunciation list used for names.
- [ ] Equations >= 44 px (16:9) / 52 px (9:16), inside safe areas.
- [ ] Description lists sources and the assumed background.

## Common mistakes

- Starting with the definition instead of the puzzle.
- Animating everything at once; the eye cannot follow two moving objects plus a formula.
- "Proof by animation" that only shows one case.
- Changing colour meaning mid-video (blue was vector x, later blue is a basis).
- Over-crediting a single genius; history is usually more distributed.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The intuition beat feels slow | Cut narration; let the animation carry 5-8 s silent with a soft cue. |
| Viewers lost at the formal step | Add a "translation table" frame: picture element -> symbol. |
| Topic too advanced for the target level | Split: first video builds the tool, second uses it. |
| LaTeX fails to render in Manim | See `manim-animation-engine` troubleshooting; fall back to pre-rendered SVG. |
| A comment points out an error | Verify; pin a correction with timestamp; fix in captions if possible. |

## Works with

- Strategy and research: `channel-niche-strategy`, `topic-discovery`, `deep-topic-research`, `source-verification`, `story-architecture`.
- Writing and voice: `retention-scriptwriting`, `voiceover-direction`.
- Visuals: `3blue1brown-style`, `manim-animation-engine`, `deterministic-canvas-engine`, `whiteboard-sketch-style`, `visual-capitalist-data-style`, `scale-comparison-3d-style`, `ted-ed-paper-cutout-style`, `kinetic-typography-style`, `storyboard-shot-planning`.
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Files: `references/topic-bank.md`, `templates/series-plan.md`, `examples/pythagoras-dissection-video.md`.
