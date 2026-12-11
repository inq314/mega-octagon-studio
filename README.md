Mega Octagon Studio — Technical Architecture & Solver Specification
This document describes the algebraic geometry kernel, unit-octagon inventory derivation, exact boundary-chain engine, 4-phase constructive/repair solver, and partial-board auto-completer powering ⁠index.html⁠.
For a non-technical overview, puzzle history, and user guide, see README1.md.
1. Problem Formulation & Combinatorial Invariants
The Mega Octagon (Octamandalagon) is a ￼-symmetric exact-cover tiling problem on a regular octagon of edge length L = 13.
2. Derivation of the Slice Inventory via Unit-Octagon Dissection
The 70-piece slice inventory is not an arbitrary selection of filler polygons; it is uniquely determined by overlaying each of the 21 simple equilateral 8-gons (⁠#1–#21⁠) inside a unit regular octagon ￼ and collecting the complement ￼:
1. 15 Direct Complements: For 15 of the 21 shapes (⁠#1–#3⁠, ⁠#5–#13⁠, ⁠#15⁠, ⁠#17⁠, ⁠#21⁠), ￼ decomposes directly into 4-gons (⁠#23⁠) and 6-gons (⁠#24⁠, ⁠#26⁠) with no further cuts, yielding ⁠23× #23⁠, ⁠7× #24⁠, and ⁠2× #26⁠.
2. 6 Complementary-8-gon Minimal Splits: For the remaining 6 shapes (⁠#4⁠, ⁠#14⁠, ⁠#16⁠, ⁠#18⁠, ⁠#19⁠, ⁠#20⁠), ￼ contains a duplicate 8-gon void (⁠#14⁠, ⁠#4⁠, or ⁠#8⁠). Enforcing uniqueness of each 8-gon per slice and applying the minimal unit-edge cut to each void gives:
￼ ⁠#14⁠ void (in ⁠#4⁠, ⁠#16⁠, ⁠#20⁠) ￼ ⁠#23 + #25⁠
￼ ⁠#4⁠ void (in ⁠#14⁠, ⁠#19⁠) ￼ ⁠#24 + #27⁠
￼ ⁠#8⁠ void (in ⁠#18⁠, alongside ⁠#27⁠) ￼ ⁠#23 + #24⁠
These 6 dissections contribute ⁠8× #23⁠, ⁠3× #24⁠, ⁠3× #25⁠, and ⁠3× #27⁠.
Summing both groups yields the exact slice inventory: 21 8-gons, 15 6-gons (⁠10× #24⁠, ⁠3× #25⁠, ⁠2× #26⁠), and 34 4-gons (⁠31× #23⁠, ⁠3× #27⁠) ￼ pieces per slice (￼ total).
￼ Reconciliation with the 696-Piece Variant: Since ⁠#24⁠ ￼, ⁠#25⁠ ￼, and ⁠#26⁠ ￼, subdividing all 15 hexagons per slice into 4-gons yields ￼ pieces per slice, or ￼ surrounding pieces—matching the 696-piece count cited in Florence Siegel's Discovering a Bridge.
3. Exact ￼ Algebraic Geometry Engine
To eliminate floating-point drift during hundreds of polygon subtractions, cavity extractions, and ￼ rotations, the inline Web Worker represents every vertex exactly as a 4-tuple of integers:
Core Algebraic Operations
4. Zero-Seed 4-Phase Constructive & Repair Solver
Traditional exact-cover approaches (such as De Bruijn 4-grid MILP) are restricted to a fixed underlying rhombic dual mesh, producing visually repetitive outer rims. Instead, Mega Octagon Studio implements a grid-free, zero-seed 4-phase algorithm modeled on human constructive solving:
Phase 1: Uniform Center-Collar Seeding
￼ On depth ⁠0⁠ of the innermost shell touching ￼, size heuristics are disabled so the solver samples uniformly across all legal collar attachments, guaranteeing high macro-diversity from the origin outward.
Phase 2: Outward Milestone Growth (⁠fillRegionZ8⁠)
￼ Selects a randomized concentric milestone schedule (e.g., ⁠[3, 7, 9, 11, 13]⁠, ⁠[5, 9, 13]⁠, or ⁠[7, 13]⁠) according to the chosen style (⁠mix⁠, ⁠shells⁠, ⁠organic⁠, ⁠core⁠).
￼ Corner Selection (⁠pickTargetCorner⁠):
1. Smallest enclosed pocket not containing the origin (prevents stranded islands).
2. Sharpest acute/right trap (￼), innermost first.
3. Sharpest, innermost corner on the active outward frontier.
￼ Two-Lane Branching: Candidates are split into main pieces (⁠#1–#21⁠, ⁠#24–#26⁠, prioritized by exact corner-angle fit and large/awkward 8-gon burn-down) and glue pieces (⁠#23⁠, ⁠#27⁠), testing up to 6 main moves and 4 glue moves per node with controlled random jitter.
￼ Immediate Lookahead Pruning: Rejects any placement whose ￼ subtraction produces a positive-area loop smaller than ￼ or a ￼ spike.
Phase 3: Relaxed-Inventory Border Closure
￼ To avoid combinatorial blowup near the Side-13 rim, the solver is permitted to temporarily borrow extra ⁠#23⁠ rhombi or ⁠#27⁠ squares (with a ⁠+10⁠ score penalty) to achieve 100% geometric coverage of ￼ quickly.
Phase 4: Endgame Interior-Swap Debt Repair (⁠repairDebtZ8⁠) & Organic Polish
￼ Computes the exact inventory debt vector ￼.
￼ While ￼:
1. Selects the hardest unplaced piece ￼ (largest 8-gon first).
2. Builds the exact shared-edge adjacency graph of all 560 placed polygons.
3. Samples a contiguous, ￼-disjoint 3–8 piece cavity anchored on an overused glue piece.
4. Runs ⁠solveCavityZ8⁠ (exact sharpest-corner backtracker with memoized dead-state pruning) on the cavity using ⁠cavity_pieces + missing_pieces⁠ while forcing ￼ into the replacement. Because the pool excludes excess pieces outside the cavity, every accepted swap strictly reduces total debt.
5. If no direct swap fits, performs a local same-inventory shuffle around excess nodes to coalesce small glue pieces.
￼ Organic Polish (⁠polishCrossWall⁠): In ⁠organic⁠ and ⁠mix⁠ modes, re-tiles 2–4 random 6–9 piece cavities straddling milestone walls to dissolve straight concentric seams.
￼ Exact Verification (⁠verifyExact561⁠): Confirms exact inventory counts and verifies that the algebraic boundary chain of ￼ cancels identically to ⁠0⁠ edges.
5. Partial-Board Auto-Completer (⁠runComplete⁠)
When the user invokes Complete on a partially filled board:
1. Exact Lattice Snapping (⁠appPieceToZ8Entry⁠): Maps each user-placed piece's floating-point ⁠(x, y, rot, flipped)⁠ back onto its exact ￼ anchor via binary search over a precomputed sorted scalar table, enforcing a_x \equiv a_y \pmod 2.
2. Pre-Validation: Verifies inventory bounds, containment within ￼, and zero pairwise or ￼ self-overlaps.
3. Locked-Prefix Solving: Identifies the smallest enclosing milestone ￼, subtracts all ￼ user edges from ￼, and runs Phases 2–4 with ⁠lockedCount = N_user⁠ so user pieces are never modified during cavity sampling or debt repair.
4. Assisted Fallback: If a tight user-created border deadlock prevents strict-lock completion, the worker automatically retries Phase 4 with ⁠lockedCount = 0⁠ (interior swaps permitted across all pieces) and notifies the user that Undo is available.
6. Single-File Web Architecture & Deployment
