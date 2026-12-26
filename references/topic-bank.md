# Maths Topic Bank and Source Procedures

## Topic bank (by pillar)

Each row: topic | level | the one picture that carries it | likely engine.

### Visual proofs
| Topic | Level | Key picture | Engine |
| --- | --- | --- | --- |
| Pythagorean theorem by rearrangement | M0 | Four triangles slide inside a square | Manim or Canvas |
| Sum of first n integers | M0 | Two staircases form a rectangle | Canvas |
| Geometric series 1/2 + 1/4 + ... = 1 | M0 | Square halved repeatedly | Canvas |
| Infinitely many primes | M1 | Product of a finite list plus one, factor tree | Manim |
| Irrationality of sqrt(2) | M1 | Shrinking square-in-square descent | Manim |
| AM-GM inequality | M1 | Rectangle vs square of equal perimeter | Manim |
| Cauchy-Schwarz | M2 | Projection shadow of one vector on another | Manim |

### Puzzles and games
| Topic | Level | Key picture | Engine |
| --- | --- | --- | --- |
| Monty Hall | M0 | 100 doors, 98 opened | Canvas simulation |
| Hat-colour puzzles | M1 | Line of figures, parity bit | Canvas / stickman |
| Nim and binary | M1 | Heaps as binary columns, XOR row | Manim |
| Secretary problem (1/e) | M1 | Candidate stream, threshold line | Canvas + chart |
| Gambler's ruin | M1 | Random walk between two walls | Canvas simulation |

### Big ideas
| Topic | Level | Key picture | Engine |
| --- | --- | --- | --- |
| Hilbert's hotel | M0 | Corridor of rooms shifting | Canvas |
| Diagonal argument | M1 | Table with a highlighted diagonal flipping | Manim |
| Dimension (fractal) | M1 | Scale a shape by 2, count copies | Manim |
| Symmetry groups of a square | M2 | Square with labelled corners and a Cayley table | Manim |
| Topology: coffee cup and doughnut | M1 | Continuous morph with a held hole | Manim 3D |

### Tools that power the world
| Topic | Level | Key picture | Engine |
| --- | --- | --- | --- |
| Fourier series | M1-M2 | Chain of rotating circles drawing a curve | Manim |
| PageRank as eigenvector | M2 | Random surfer on a small graph converging | Manim |
| Error-correcting codes | M1 | Cube corners, Hamming distance | Manim 3D |
| Bayes' theorem | M1 | Area diagram of a population | Canvas |
| Linear regression as projection | M2 | Data vector projected onto a plane | Manim 3D |

### History and people
| Topic | Level | Key picture | Engine |
| --- | --- | --- | --- |
| Quintic unsolvability (Abel, Galois) | M2 | Root permutations dance | Manim + paper-cutout |
| Calculus priority dispute | M1 | Letters and dates timeline | noir dossier / paper-cutout |
| Women of computing mathematics | M1 | Hand calculations to machines | documentary styles |

## Source procedures

### Checking a theorem statement
1. Find it in a textbook or a refereed paper; record author, title, edition, theorem number.
2. Copy hypotheses exactly into the ledger; note which you will omit on screen and why.
3. Test the boundary: what breaks if a hypothesis is dropped? Keep the counterexample for the generalisation beat.

### Checking a computation or number
1. Compute independently (SymPy / SageMath / by hand). Store the snippet in `research/checks/`.
2. For sequences, look up OEIS and confirm the first 10 terms match.
3. Round consistently; state precision on screen ("about 0.37, exactly 1/e as n grows").

### Checking history
1. MacTutor for orientation; then a primary source or a scholarly history.
2. Mark dates as "c." when uncertain; avoid famous-but-dubious anecdotes unless labelled as legend.

### Timely results
1. Locate the arXiv ID and version; read abstract, introduction, main theorem.
2. Look for expert commentary (Quanta article, blog posts by named mathematicians, MathOverflow threads).
3. If formalised (e.g. in Lean), link the formal statement; this is strong but still say what is formalised.
4. Wording: "a preprint posted in <month year> claims ..." until refereed.

## Pronunciation list starter

Keep `voice/pronunciations.md`: names (Euler "OY-ler", Galois "gal-WAH", Noether "NUR-ter", Ramanujan "rah-MAH-noo-jun"), symbols (aleph-null, "f of x", "x sub n").
