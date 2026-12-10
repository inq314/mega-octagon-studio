Mega Octagon Studio
Mega Octagon Studio is a live, single-file interactive puzzle board and zero-seed solver for Octamandalagon, a 561-piece octagonal mandala tiling puzzle.
￼ Play Live: https://inq314.github.io/mega-octagon-studio/
￼ Technical Deep Dive: README_TECHNICAL.md
History of the Puzzle
Octamandalagon was invented in 1980 by Queens, New York artist Florence Siegel. As she recounted in her essay Discovering a Bridge, Siegel was listening to Bach's Goldberg Variations and thinking about the 8 letters of her name when she began reordering the 8 unit-length edge vectors of a regular octagon. Out of 55 possible closed paths, she discovered all 21 non-self-intersecting equilateral 8-gons with four pairs of parallel sides.
By dissecting 168 unit octagons (21 shapes repeated across 8 radially symmetric slices) and arranging them around 1 intact central unit octagon, she created an embracing Side-13 "mother octagon" mandala (￼ unit octagons).
Decades later, Seth Friedman took up the physical puzzle, studied its geometry and solving strategies by hand, and worked to formalize and automate it—translating the physical 6-color piece set and human constructive solving methods into this live, zero-seed browser studio and auto-completer.
How the 4-Sided and 6-Sided Pieces Are Discovered
At first glance, the piece counts in each slice—21 unique 8-gons, 15 six-sided pieces (⁠10× #24⁠, ⁠3× #25⁠, ⁠2× #26⁠), and 34 four-sided pieces (⁠31× #23⁠, ⁠3× #27⁠)—look strangely specific. None of them are arbitrary filler. Every smaller piece and its exact count comes from overlaying each of the 21 irregular 8-gons inside a regular unit octagon and keeping the leftover scraps:
1. 15 Direct Overlays: For 15 of the 21 shapes, the empty space left inside the unit octagon is already cleanly partitioned into 4-sided rhombi (⁠#23⁠) and 6-sided hexagons (⁠#24⁠, ⁠#26⁠). Lifting those pockets out directly yields 23 rhombi (⁠#23⁠), 7 bevel shoes (⁠#24⁠), and 2 long hexagons (⁠#26⁠).
2. 6 Complementary-8-gon Overlays: For the remaining 6 shapes (⁠#4⁠, ⁠#14⁠, ⁠#16⁠, ⁠#18⁠, ⁠#19⁠, ⁠#20⁠), the leftover void inside the unit octagon contains another one of the 21 8-gons (⁠#14⁠, ⁠#4⁠, or ⁠#8⁠). Because each 8-gon appears only once per slice, each duplicate 8-gon void is split with a single unit-length cut into the fewest possible smaller pieces:
￼ ⁠#14⁠ void (appears 3 times) splits into ⁠#23 + #25⁠ (creating all 3 ⁠#25⁠ chevrons).
￼ ⁠#4⁠ void (appears 2 times) splits into ⁠#24 + #27⁠.
￼ ⁠#8⁠ void (left by ⁠#18⁠ alongside a ⁠#27⁠ square) splits into ⁠#23 + #24⁠.
Together, these 6 overlays add 8 rhombi (⁠#23⁠), 3 bevel shoes (⁠#24⁠), 3 chevrons (⁠#25⁠), and 3 unit squares (⁠#27⁠).
Combining both groups gives 70 pieces per slice (￼), or ￼ pieces across the full Mega Octagon.
Physical 6-Color Palette
The studio mirrors the physical 6-color paint scheme so digital layouts map directly to real pieces:
￼ Pink (4 / slice): ⁠#5⁠, ⁠#9⁠, ⁠#14⁠, ⁠#20⁠
￼ Red (3 / slice): ⁠#2⁠, ⁠#6⁠, ⁠#12⁠
￼ Blue (7 / slice): ⁠#4⁠, ⁠#7⁠, ⁠#8⁠, ⁠#10⁠, ⁠#13⁠, ⁠#17⁠, ⁠#21⁠
￼ Black (7 / slice): ⁠#1⁠, ⁠#3⁠, ⁠#11⁠, ⁠#15⁠, ⁠#16⁠, ⁠#18⁠, ⁠#19⁠
￼ Yellow · 6-Sided (15 / slice): ⁠10× #24⁠, ⁠3× #25⁠, ⁠2× #26⁠
￼ Whitish · 4-Sided (34 / slice): ⁠31× #23⁠, ⁠3× #27⁠
￼ Center ⁠#0⁠: Pick any of the 6 colors from the swatch bar above the tray.
Features & Controls
￼ Generate New: Runs a live, zero-seed solver in your browser to invent a brand-new verified 561-piece solution from an empty frame (with Surprise Mix, Concentric Shells, Organic Tapestry, and Tight Core styles).
￼ Complete: Place any number of pieces manually around Center ⁠#0⁠ (or load a partial JSON) and tap Complete to automatically finish the rest of the board while keeping your placed pieces locked.
￼ Animate: Toggle ring-by-ring outward assembly animation.
￼ Guidelines: Cycle through All, Octagons (⁠L = 2..12⁠), Slices (8-way radial dividers), or Off.
￼ Transforms & Editing: Rotate Left (⁠Q⁠), Rotate Right (⁠R⁠/⁠E⁠), Flip (⁠F⁠), Undo (⁠Ctrl/Cmd+Z⁠), Delete (⁠Del⁠/⁠Backspace⁠), and Tall Tray toggle on mobile/iPhone.
￼ Import / Export JSON: Save or load full and partial boards in v4 JSON format.
